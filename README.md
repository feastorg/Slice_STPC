# Stepper Motor Controller Carrier (STPC)

STPC drives four stepper motors from swappable StepStick driver modules
(TMC2209, A4988 or DRV8825) lying flat on the board. A Raspberry Pi Pico makes
every axis's STEP and DIR pulses and configures TMC2209 modules over one UART,
and a TPS26631 eFuse (U2) switches the shared motor supply and limits it to 4.5 A.
Closed-loop control with a motor-mounted encoder
([stepper-encoder](https://github.com/feastorg/stepper-encoder)) per axis is
planned in [#29](https://github.com/feastorg/Slice_STPC/issues/29).

**Board:** L, 100 × 145 mm · **MCU:** Raspberry Pi Pico (RP2040) ·
**Generation:** G3 · details in [`slice.yaml`](slice.yaml)

**Site:** [schematic, board renders, fab outputs and case](https://feastorg.github.io/hardware/Slice_STPC/)

## Connections

The bus socket on this board is J2.

| Ref | Label on the board | What it carries |
| --- | --- | --- |
| J1 | VM+, GND | motor supply in, 12-24 V, up to 4 A for all four axes: **pin 1 VM_IN (+)**, pin 2 GND. Pin 1 is the rounded-square pad. |
| J3-J6 | MOTOR 0-3: 2B, 2A, 1A, 1B | motors 0-3: pin 1 1B, pin 2 1A (coil 1), pin 3 2A, pin 4 2B (coil 2). The wire openings face outwards, over the board edge. 2.54 mm terminals: a recorded exception to the fleet's 3.5/5.0 mm rule (only these fit the front edge with four RJ45s). Set drivers to at most 0.7 A rms per coil: see [Layers and coil current](#layers-and-coil-current) |
| J7-J10 | ENC0-3 | encoders 0-3, RJ45 for shielded Cat5e, RS-422: pins 1/2 SCK+/-, 3/6 MISO+/-, 4 +5 V (0.2 A PTC), 5 GND, 7/8 CS+/-; shield to GND. **Not for Ethernet or a CAN fieldbus:** see [Encoders](#encoders-limits-and-aux-header) |
| J11 | AUX (inside the case) | 2x8 IDC header, ribbon out through a panel notch: see [AUX header](#aux-header-j11) |

## Driver sockets

A3-A6 take Pololu-format (StepStick) modules for axes 0-3. Each socket's logic
runs at 3.3 V; VMOT is the switched motor supply, with a 100 µF 50 V polymer
capacitor at each socket's VMOT pin (the modules carry their own ceramics).
All four share one active-low ENABLE (see [E-stop](#e-stop)).

Each socket has four solder jumpers, set for the module fitted:

| Jumper | Socket pin | TMC2209 (default) | A4988 / DRV8825 |
| --- | --- | --- | --- |
| MS1 | MS1 | UART address bit 0 | microstep bit, bridge = high |
| MS2 | MS2 | UART address bit 1 | microstep bit, bridge = high |
| MS3/UART (3-pad) | 4th from EN | UART side bridged (modules with UART on this pin, e.g. XDG) | **cut the default UART bridge**; bridge to the +3V3 side for MS3 high, or leave open |
| RST (3-pad) | 5th from EN | open; bridge to UART for modules that carry UART on this pin (BTT TMC2209 V1.3) | open, or bridge to SLP |

MS1 and MS2 come bridged so that socket *n* answers at UART address *n*
(A3: open/open, A4: MS1, A5: MS2, A6: both). **They also set a TMC2209's microsteps** until firmware
sets them over UART: 8 at A3, 32 at A4, 64 at A5 and 16 at A6 (TMC2209 data sheet, Rev. 1.09, section 3.4).
A TMC2208 has another table.

The UART line is also the TMC2209's PDN_UART pin. While it is low, the chip lowers its holding current by
itself, to 53 % by default. A UART line at rest is high, and the holding current then stays at the full value.
Firmware should set `pdn_disable` and choose the holding current with IHOLD (sections 3.4, 5.1 and 5.2).

Each socket's RST has a 15 k pull-up to 3.3 V (R55-R58), so an A4988 or DRV8825 is out of reset with
its RST jumper open. SLP has none: the module must pull it up itself, or bridge RST to SLP.
The value is 15 k because the RST jumpers can also join UART. With all four bridged, the pull-ups are
3.75 k in parallel, and R22 (1 k) pulls the line down to 0.69 V. With 10 k it would be 0.94 V, too near
the TMC2209's low limit of 0.99 V (0.3 of 3.3 V: data sheet, section 20.2).

The board marks two corners of each socket, VM (pin 8) and DIR (pin 16). Match them to the module's
own marks before fitting it: A5 and A6 are turned 180° from A3 and A4.

Check the module's own pin map before fitting it. Some TMC2209 modules carry
SPREAD, not UART, on the 4th pin: with the default bridge, SPREAD follows the
UART line, so cut that bridge and bridge RST to UART instead. An A4988 or
DRV8825 fitted with the default jumpers reads MS3 high from the idle UART line
and its MS1/MS2 address straps as microstep bits. That gives an A4988 codes
its step table does not list, and MS3 then toggles with UART traffic to the
other sockets: cut the bridge and set all three for the step size wanted.


## Before you connect a motor

1. **Set the current limit first**, with the module's potentiometer and no motor connected. The
   formula depends on the module's sense resistors: take it from the module's own page. A TMC2209
   forgets a limit set over UART whenever VM is off: firmware must send it again after every
   VM_EN, before it raises DRV_EN.
2. **Never connect or disconnect a motor while the driver is powered.** That can destroy the driver.
   Turn VM_EN off, or the motor supply, and measure that VM has fallen, between the module's VM
   and GND pins: 400 uF can hold several volts for a while.

## Layers and coil current

In1 is an unbroken ground plane under the front copper. The coil lanes run on In2, with the other
inner tracks. The back copper's reference is In2, so it is cut where back tracks cross a coil lane.

The lanes are 0.8 mm wide, and narrower where they pass socket pins and vias: 0.5 mm at the least,
for up to 15 mm. **Order 1 oz inner copper**, as the order sheet says: at 0.7 A rms the narrowest
lane then rises 9 K by IPC-2221 at the nominal 35 µm, and 21 K at 1 A. On 0.5 oz inner copper the
same formula gives 29 K at 0.7 A at the nominal 17.5 µm, or 37 K at a finished 15.2 µm.

These lanes set the 0.7 A, not the driver: the TMC2209's data sheet gives 1.4 A rms per coil as a design
value (section 20.1).

## Encoders, limits and AUX header

The "Encoders and AUX" sheet joins the Pico to four motor-mounted encoders
([stepper-encoder](https://github.com/feastorg/stepper-encoder)) and to the AUX
header.

- **Selects.** GPIO16-18 give an address and GPIO19 enables it (LOW). U9
  (74HC138) turns address 0-3 into that port's chip select, 4 into the limit
  register's load and 5 into its read. U10 (74HC151) puts the same address's
  data on CIPO: port 0-3's MISO, or the limit register's output at 5.
- **Encoder ports J7-J10.** RS-422 on shielded Cat5e: U6 and U7 (AM26C31, 5 V)
  drive SCK and CS, fed through U13 (SN74LVC8T245, 3.3 V to 5 V); U8
  (AM26LV32E, 3.3 V) receives MISO. Each port terminates
  MISO in 120 ohm and biases it high (680 ohm up and down) so an unplugged
  cable reads 0xFFFF, and feeds +5 V to the module through a 0.2 A PTC. The
  module reads its angle register only: MOSI is not carried. 0xFFFF has valid parity, so parity
  does not show an unplugged encoder: test the error flag EF (bit 14), which must be 0.
- **Never plug a network, PoE or CAN fieldbus cable into J7-J10.**
  [can-nano-shield-fieldbus](https://github.com/feastorg/can-nano-shield-fieldbus) has the same jack,
  with its supply on pin 8, up to 24 V. That pin is CS- here, an output of U7 rated for 7 V at most:
  it will probably destroy U7. Label the encoder cables at both ends.
- **Encoder faults that parity and EF do not show.** `0x0000` has valid parity and EF clear, so it
  reads as angle 0. MISO+ shorted to GND, or an open SCK wire, can give it. A magnet that is weak or
  has fallen off does not set EF either, and the angle may then be noise. So the firmware must also:
  - **Discard `0x0000`** and keep the last angle. The true angle 0 sends the same frame, so a single
    one is no fault. Ten in a row, taken at least 1 ms apart, are.
  - **Stop on ten identical frames** while the motor is commanded to move by more than one encoder
    count (0.022°) per frame.
  - **Compare the angle change with the steps sent, and stop at a difference of 5°.** A 1.8° motor
    that loses its place slips by 7.2° at a time. Its lag under load, up to 1.8°, and the encoder's
    error, up to 2.4° between two angles, make 4.2° and stay below the limit.
  - **Before it closes the loop, make a short slow move each way** and require the angle to follow in
    the right direction and by the right amount.

  The ten frames and the 5° are my starting values, not tested: the bench must confirm them.
- **Encoder SPI clock.** Start at 1 MHz: U10's 74HC151 at 3.3 V adds up to
  about 126 ns to MISO, so 4 MHz does not fit without sampling late (PIO can).
  The bench test ([#30](https://github.com/feastorg/Slice_STPC/issues/30))
  sets the final clock.
- **Limit inputs** come in on the AUX header: each has a 10 k pull-up to 3.3 V,
  then 10 k and 10 nF into U11 (74HC165). A switch to GND reads LOW. Read them
  with address 4 (load), then address 5 and eight SPI clocks in SPI mode 0:
  four zeros (unused inputs D7-D4), then LIM3, LIM2, LIM1, LIM0. In mode 1, the
  encoders' mode, every bit arrives one place early, so the value read is doubled.
- **External drivers** (DM542/TB6600 class, opto inputs, common anode): U12
  (SN74LVC8T245, 3.3 V to 5 V, 32 mA) sinks STEP- and DIR- of each axis from
  the same STEP and DIR lines as the sockets, and is three-stated while the
  drivers are disabled (nEN high: e-stop or firmware), so no pulses reach them.
  Q5 (AO3400A) sinks ENA- at the same time, which disables DM542/TB6600-class
  drivers. Set the drivers' signal level to 5 V (DM542: switch S2). An output
  LOW turns the opto on, so **keep STEP HIGH on all four axes whenever they do not step.**
  Enabling is then not also a step edge, and U12 stays inside its limits: an opto input takes about
  13 mA (270 Ω and 1.2 V, assumed for a DM542), so STEP and DIR low on four axes are about 107 mA,
  and U12's ground pins may carry 100 mA (SCES584D, 5.1). With STEP HIGH it is 53 mA at most between steps.
- **An external driver keeps holding its motor when this Slice has no power.** Q5 can disable it only
  while +3V3 is up. With the Loaf off, the ribbon out or the Pico missing, a driver on its own supply
  is enabled and holds, during an e-stop too. No pulses reach it, because U12 is off. Cut the driver's
  own supply for a stop that must release the motor.
- **No back-feed between the rails.** On USB alone (bus unpowered), +5V is off
  while the Pico's 3.3 V is on. U12 and U13 isolate the 5 V parts: with either
  supply off their outputs are high-impedance (Ioff), so they drive no unpowered
  5 V input. The status LED is the exception: R59 limits it to about 6 mA, and firmware
  should keep GPIO0 low then. D2 (1N5819HW, 1 A) keeps the Pico's USB 5 V off +5V,
  apart from its leakage (50 µA at most at 25 °C), so USB does not feed the bus +12V
  either.
- **The 5 V buck starts at about 7.6 V on the bus (8.1 V at most) and stops at about 6.7 V
  (7.4 V at most),** so it stays off on a bus that only another Slice's USB feeds. A bus dip
  below 7.4 V can switch off +5V and, without the Pico's own USB, reset the Pico. The motor
  supply then goes off too: the motors lose their torque, and the TMC2209s their settings.
- **Firmware:** change SEL_A0-A2 only while SEL_nEN is HIGH, or a chip select
  can glitch.

### Supply budget

Worst case, from the parts' datasheets:

| +3V3, from the Pico's regulator | mA |
| --- | --- |
| Four A4988 modules, 8 mA each | 32 |
| U8 (AM26LV32E) | 17 |
| MISO bias on four ports (R33, R36, R39, R42), 4.9 mA each | 19.4 |
| R21, while the drivers are enabled | 4.9 |
| Pull-ups and address jumpers | 5 |
| U3, U9-U13 | 2.5 |
| **Total** | **81** |

The Pico's datasheet asks for less than 300 mA outside the Pico, so about 220 mA is left. That is
room for modules that take more than an A4988, up to about 60 mA each. A TMC2209 takes 30 µA at most
from this rail, without its pull-downs and output loads (data sheet, section 20.2). A module's other parts
come on top: check its page.

| +5V, from U1 (AP63205, 2 A) | A |
| --- | --- |
| Encoder ports, four at their fuses' 0.2 A | 0.80 |
| AUX header, at F5's 0.5 A | 0.50 |
| U6 and U7, eight RS-422 pairs into 120 Ω, 5 V across each at the most | 0.33 |
| The Pico and +3V3, through D2 | 0.17 |
| Status LED | 0.04 |
| **Total** | **1.84** |

The D2 figure takes 96 mA at 5 V for the Pico, the highest in its datasheet, and an efficiency of
85 % for its regulator, which is my assumption. With all 300 mA of +3V3 in use D2 carries 0.36 A and
the +5V total is 2.03 A: then take less from the encoder or AUX supply.

### AUX header J11

| Pin | Net | Pin | Net |
| --- | --- | --- | --- |
| 1 | +5 V (common anode, 0.5 A PTC F5, nSMD050-33V) | 2 | ENA- (all axes) |
| 3 | STEP0- | 4 | DIR0- |
| 5 | STEP1- | 6 | DIR1- |
| 7 | STEP2- | 8 | DIR2- |
| 9 | STEP3- | 10 | DIR3- |
| 11 | LIM0 | 12 | LIM1 |
| 13 | LIM2 | 14 | LIM3 |
| 15 | GND | 16 | GND |

## Pico pin map

| Pin | GPIO | Net | Purpose |
| --- | --- | --- | --- |
| 1 | GPIO0 | LED | WS2812B status LED, through R59 (430 Ω) |
| 2 | GPIO1 | ESTOP_MCU | e-stop input (buffered bus e-stop), LOW = stop |
| 4 | GPIO2 | SCLK | encoder SPI clock; also clocks the limit register |
| 5 | GPIO3 | VM_EN | motor supply on, HIGH = on (U2 SHDN through R20; R7 holds it off) |
| 6 | GPIO4 | CIPO | encoder SPI data in, from the port U10 selects |
| 7 | GPIO5 | MOT_FLT | U2 fault, LOW on a latched fault, over-voltage, undervoltage or reverse current; HIGH with J1 unpowered |
| 9, 10 | GPIO6, GPIO7 | TMC_TX, TMC_RX | TMC2209 UART (TX through 1 k, RX through 100 Ω, one wire to the sockets). **Needs a PIO UART:** the RP2040 has only UART1 CTS and RTS on these two pins |
| 11, 12, 14, 15 | GPIO8-11 | STEP3, STEP2, STEP1, STEP0 | step pulses (100 Ω to each socket) |
| 16, 17, 19, 20 | GPIO12-15 | DIR0, DIR1, DIR2, DIR3 | directions (100 Ω to each socket) |
| 21, 22, 24 | GPIO16-18 | SEL_A0-SEL_A2 | select address: 0-3 encoder ports, 4 load the limit register, 5 read it |
| 25 | GPIO19 | SEL_nEN | select enable, LOW = selected (R44 pull-up: nothing selected at boot) |
| 26, 27 | GPIO20, GPIO21 | I2C0 SDA, SCL | bus I2C, through JP2 and JP1 and the U4 translator |
| 29 | GPIO22 | INT | bus INT, through JP3 and U5 |
| 31 | GPIO26 | SYNC | bus SYNC, through JP4 and U5 |
| 32 | GPIO27 | DRV_EN | drivers enabled, HIGH = enabled (R2 pull-down) |
| 34 | GPIO28 (ADC2) | MOT_IMON | motor supply current, 0.31 V/A, for reporting only: C10 delays it by 0.11 ms, so do not base a fast trip on it |

## Status

- Built: not yet built. The silkscreen title reads
  `BREAD Slice / Stepper Motor Controller Carrier / SLC_STPC / G3 r3 12-2026`. The `g3-r2` release is an older layout.
- Assembly: snap the JLC panel's rails off and sand the edge before soldering the
  hand parts. Soldered by hand: A2 (Pico), A3-A6 (sockets), D1, J1, J2, J3-J11, Q1 and TP1-TP4.
  The wire openings of J1 and J3-J6 face the board edge.
- Holes of the hand parts. JLC holds a plated hole to +0.13 / -0.08 mm
  ([PCB capabilities](https://jlcpcb.com/capabilities/pcb-capabilities), read 2026-12-24):

  | Ref | Part | Its pin | Hole, and at least |
  | --- | --- | --- | --- |
  | A3-A6 | two 1x08 sockets each, Sullins PPTC081LFBN-RC | 0.75 × 0.40 mm, 0.85 mm across the corners | 1.02 mm, 0.94 mm |
  | J3-J6 | Dorabo DB125-2.54-4P-GN-S | 0.85 × 0.50 mm, 0.99 mm across the corners | 1.20 mm, 1.12 mm |

  Both are the makers' own hole sizes. The module's pins go into the sockets, not into the board.
  Boards made from an earlier commit have 0.8 mm holes at A3-A6, and these sockets do not fit them.
- U2 (TPS26631PWPT, C2832195) had no stock at JLC on 2026-12-23, and neither had the
  TPS26631PWPR (C2866319). Pre-order it at JLC before the board order, or leave it out of the
  order and solder it by hand with hot air, as Q1: its pad under the body must be soldered.
  Do not take the TPS26633 or TPS26636 in the same package: they clamp at 35 V and 39 V and
  cannot cut off at 27.6 V.
- Tested: no bench records yet. Do the [first power-up](docs/testing.md) before you connect a motor.

## Use

Firmware: none yet; `firmware/` holds a placeholder
([#34](https://github.com/feastorg/Slice_STPC/issues/34)). Firmware must read
the e-stop (GPIO1 on the Pico) with no internal pull-up, as
[Slice firmware](https://github.com/feastorg/bread-infra/blob/main/spec/slice/firmware.md#e-stop-input)
requires of a G3 board.

**Print over USB.** GPIO0 and GPIO1 are also the default serial port of the Pico SDK and of
Arduino's `Serial1`. Left on, its output only garbles the LED on GPIO0, and GPIO1 still reads
the stop. Turn it off with `pico_enable_stdio_uart(<target> 0)`. Never make GPIO1 an output.
Do not wire a debug probe's serial lines to GPIO0 and GPIO1: the probe's TX would hold GPIO1 HIGH
and hide a stop from the firmware.

- Motor supply: 12-24 V on J1, up to 4 A total for the four axes (U2 limits it at
  4.5 A, 4.19 A minimum; R5 4.02 k). Q1 blocks a
  reversed supply whose negative is separate from the Loaf's, and D3 is
  bidirectional, so it does not conduct on one either.
  Check the polarity, and fit a 5 A fuse in the + lead, at the supply. U2 turns on above
  9.6 V and off below 8.9 V, and only while GPIO3 is high.
- **Use a motor supply whose negative is not joined to the Loaf's,** also not by a laptop
  on USB. Joined, the bus ground carries motor current even with correct wiring: by
  calculation 2.6 of 4 A with 1 m of AWG18 as GND lead, 1.3 A with 5 mΩ. Readings on other
  Slices may then shift. If you must join them, keep that lead short and thick. Connect
  J1's GND first and remove it last, supply off: with it loose, the bus ground carries all
  of it. Swapped wires short the supply through it, and Q1 and D3 do not stop that.
- U2 cuts the motor supply off above 27.6 V (R53/R54 on OVP; 26.5-28.7 V with
  1 % parts and U2's own ±2 %), below the 29 V up to which the TMC2209 works; a 24 V supply has 10 %
  headroom to the lowest trip.
- An over-current or a thermal fault latches the motor supply off until GPIO3
  is cycled or the power is; GPIO5 reads LOW while latched. **An over-voltage does not latch:** the supply
  comes back by itself when J1 falls below about 25.8 V (24.6-27.0 V), as it does after an undervoltage
  (TPS2663 data sheet SLVSE94G, 8.3.3, 8.3.4 and Table 8-1). If GPIO27 is still high the motors then hold
  again, and the TMC2209s have lost their settings: firmware must drop GPIO27 as soon as GPIO5 goes LOW.
  GPIO5 is also LOW on undervoltage and reverse current, and HIGH with J1 unpowered: HIGH does not prove
  that the motors have power.
- **Ramp motors down; do not stop a heavy load at once.** A braking motor feeds VM, and U2 lets
  nothing back into the supply. C12-C15 (400 µF) take 52 mJ from 24 V to 28.9 V. Above that D4
  (SMBJ26A) conducts: from 28.9-31.9 V at 1 mA, and about 0.7 V more per ampere. It takes 600 W for
  1 ms, or about 1 W for long, so it catches a short stop only. It does not cover a load that drives
  the motor (a falling weight), a long fast ramp, or a motor turned fast by hand, and it can let VM
  pass the TMC2209's 29 V, and also 32 V, its absolute maximum with a motor (sections 19 and 20.1).
  Those need an external brake resistor.
- TMC2209 modules lose their UART settings when the motor supply is off:
  firmware sends them again after turning it on.
- The bus jumpers JP1-JP4 are bridged by default; cut one to isolate that bus
  line from the Pico. The bus stays 5 V: U4 and U5 translate it to the Pico's
  3.3 V ([#11](https://github.com/feastorg/Slice_STPC/issues/11)). Drive INT
  open-drain (low, or released): another Slice may pull it low while this one
  drives it high, and U5 would join the two. INT's pull-up R19 (10 k to the bus 5 V)
  is behind JP22, open by default: close JP22 with a 5 V controller that fits
  none, leave it open with a 3.3 V controller wired straight to the bus. SI1
  does not say who provides INT's pull-up.

### E-stop

The drivers run only while the bus e-stop (J2 pin 6) is high, whatever the
firmware does. The line passes R1 (1 k) to a 100 k pull-down (R11), so an
unwired line reads low, and an SN74LVC1G17 buffer (U3) on +3V3 drives ESTOP_OK
and GPIO1 through R10 (1 k). R21 holds the shared ENABLE high (outputs off);
it goes low only through Q3 (gate ESTOP_OK) and Q4 (gate DRV_EN, GPIO27) in
series, so the Pico can turn the drivers off but cannot hold them on through
an e-stop. **The hardware does not remember a stop:** when the line goes high again and GPIO27 is
still high, the motors take holding current at once, and turn if step pulses still come. Firmware must
drop GPIO27 and its pulses on a stop. If the 3.3 V rail is down, the modules' logic, which runs from
the same rail, is unpowered, and R7 holds the motor supply off.

The motor supply stays on through an e-stop, so the TMC2209s keep their
settings; firmware may turn it off once the motors have stopped. Disabled
drivers also drop the motors' holding torque: a load that gravity or a spring
can move will move at an e-stop.

JP5 (BENCH, on the back, open by default, marked OPEN IN LOAF) pulls the line
high through R12 (10 k) for use off the Loaf; leave it open in a Loaf.
