# Stepper Motor Controller Carrier (STPC)

STPC drives four stepper motors from swappable StepStick driver modules
(TMC2209, A4988 or DRV8825) lying flat on the board. A Raspberry Pi Pico makes
every axis's STEP and DIR pulses and configures TMC2209 modules over one UART,
and a TPS26630 eFuse (U2) switches the shared motor supply and limits it to 6 A.
Closed-loop control with a motor-mounted encoder
([stepper-encoder](https://github.com/feastorg/stepper-encoder)) per axis is
planned in [#29](https://github.com/feastorg/Slice_STPC/issues/29).

**Board:** L, 100 × 145 mm · **MCU:** Raspberry Pi Pico (RP2040) ·
**Generation:** G3 · details in [`slice.yaml`](slice.yaml)

**Site:** [schematic, board renders, fab outputs and case](https://feastorg.github.io/hardware/Slice_STPC/)

> **r2 in progress.** The schematic below is r2's; the board layout is still
> r1's (four vertical stepper-card sockets) until
> [#33](https://github.com/feastorg/Slice_STPC/issues/33). The encoder ports,
> limit inputs and external-driver headers come in
> [#32](https://github.com/feastorg/Slice_STPC/issues/32).

## Connections

The bus socket on this board is J2.

| Ref | Label on the board | What it carries |
| --- | --- | --- |
| J1 | (none) | motor supply in, 12-24 V, up to 6 A for all four axes: **pin 1 VM_IN (+)**, pin 2 GND. Pin 1 is the rounded-square pad. |
| J3-J6 | (r2 layout) | motors 0-3: pin 1 1B, pin 2 1A (coil 1), pin 3 2A, pin 4 2B (coil 2) |

## Driver sockets

A3-A6 take Pololu-format (StepStick) modules for axes 0-3. Each socket's logic
runs at 3.3 V; VMOT is the switched motor supply, with 100 µF and 100 nF per
socket. All four share one active-low ENABLE (see [E-stop](#e-stop)).

Each socket has four solder jumpers, set for the module fitted:

| Jumper | Socket pin | TMC2209 (default) | A4988 / DRV8825 |
| --- | --- | --- | --- |
| MS1 | MS1 | UART address bit 0 | microstep bit, bridge = high |
| MS2 | MS2 | UART address bit 1 | microstep bit, bridge = high |
| MS3/UART (3-pad) | 4th from EN | UART side bridged (modules with UART on this pin, e.g. XDG) | **cut the default UART bridge**; bridge to the +3V3 side for MS3 high, or leave open |
| RST (3-pad) | 5th from EN | open; bridge to UART for modules that carry UART on this pin (BTT TMC2209 V1.3) | bridge to SLP |

MS1 and MS2 come bridged so that socket *n* answers at UART address *n*
(A3: open/open, A4: MS1, A5: MS2, A6: both).

Check the module's own pin map before fitting it. Some TMC2209 modules carry
SPREAD, not UART, on the 4th pin: with the default bridge, SPREAD follows the
UART line, so cut that bridge and bridge RST to UART instead. An A4988 or
DRV8825 fitted with the default jumpers reads MS3 high from the idle UART line
and its MS1/MS2 address straps as microstep bits. That gives an A4988 codes
its step table does not list, and MS3 then toggles with UART traffic to the
other sockets: cut the bridge and set all three for the step size wanted.

## Pico pin map

| Pin | GPIO | Net | Purpose |
| --- | --- | --- | --- |
| 1 | GPIO0 | ESTOP_MCU | e-stop input (buffered bus e-stop), LOW = stop |
| 2 | GPIO1 | LED | WS2812B status LED |
| 4 | GPIO2 | SCLK | encoder SPI clock (#32) |
| 5 | GPIO3 | VM_EN | motor supply on, HIGH = on (U2 SHDN through R20; R7 holds it off) |
| 6 | GPIO4 | CIPO | encoder SPI data in (#32) |
| 7 | GPIO5 | MOT_FLT | U2 fault, LOW while the motor supply is latched off |
| 9, 10 | GPIO6, GPIO7 | TMC_TX, TMC_RX | TMC2209 UART (TX through 1 k, RX through 100 Ω, one wire to the sockets) |
| 11, 12, 14, 15 | GPIO8-11 | STEP3, STEP2, STEP1, STEP0 | step pulses (100 Ω to each socket) |
| 16, 17, 19, 20 | GPIO12-15 | DIR0, DIR1, DIR2, DIR3 | directions (100 Ω to each socket) |
| 21, 22, 24, 25 | GPIO16-19 | CS3, CS2, CS1, CS0 | encoder selects (#32) |
| 26, 27 | GPIO20, GPIO21 | I2C0 SDA, SCL | bus I2C, through JP2 and JP1 and the U4 translator |
| 29 | GPIO22 | INT | bus INT, through JP3 and U5 |
| 31 | GPIO26 | SYNC | bus SYNC, through JP4 and U5 |
| 32 | GPIO27 | DRV_EN | drivers enabled, HIGH = enabled (R2 pull-down) |
| 34 | GPIO28 (ADC2) | MOT_IMON | motor supply current, 0.50 V/A |

## Status

- Built: not yet built. r1's silkscreen title reads
  `BREAD Slice / Stepper Motor Controller Carrier / SLC_STPC / G3 r1 12-2026`;
  r2 takes `G3 r2`.
- Tested: no bench records yet.

## Use

Firmware: none yet; `firmware/` holds a placeholder
([#34](https://github.com/feastorg/Slice_STPC/issues/34)). Firmware must read
the e-stop (GPIO0 on the Pico) with no internal pull-up, as
[Slice firmware](https://github.com/feastorg/bread-infra/blob/main/spec/slice/firmware.md#e-stop-input)
requires of a G3 board.

- Motor supply: 12-24 V on J1, up to 6 A total for the four axes. Q1 blocks a
  reversed supply. U2 turns on above 9.6 V and off below 8.9 V, and only while
  GPIO3 is high.
- With TMC2209 modules keep the motor supply at or below 28 V: the TMC2209's
  supply range ends at 29 V, below U2's over-voltage trip (34.3 V).
- A fault (over-current, over-voltage) latches the motor supply off until GPIO3
  is cycled or the power is; GPIO5 reads LOW while latched.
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
and GPIO0 through R10 (1 k). R21 holds the shared ENABLE high (outputs off);
it goes low only through Q3 (gate ESTOP_OK) and Q4 (gate DRV_EN, GPIO27) in
series, so the Pico can turn the drivers off but cannot hold them on through
an e-stop. If the 3.3 V rail is down, the modules' logic, which runs from the
same rail, is unpowered, and R7 holds the motor supply off.

The motor supply stays on through an e-stop, so the TMC2209s keep their
settings; firmware may turn it off once the motors have stopped. Disabled
drivers also drop the motors' holding torque: a load that gravity or a spring
can move will move at an e-stop.

JP5 (BENCH, on the back, open by default, marked OPEN IN LOAF) pulls the line
high through R12 (10 k) for use off the Loaf; leave it open in a Loaf.
