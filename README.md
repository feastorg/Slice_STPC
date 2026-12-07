# Stepper Motor Controller Carrier (STPC)

STPC carries up to four [stepper cards](https://github.com/feastorg/stepper_card),
each a DRV8825 stepper driver on a PCIe-edge card with SPI pins for an encoder.
A Raspberry Pi Pico drives every card's STEP and DIR lines, and a TPS26630 eFuse
(U2) switches the shared motor supply, limits it to 6 A and cuts it while the bus
e-stop is low.

**Board:** L, 100 × 145 mm · **MCU:** Raspberry Pi Pico (RP2040) ·
**Generation:** G3 · details in [`slice.yaml`](slice.yaml)

**Site:** [schematic, board renders, fab outputs and case](https://feastorg.github.io/Slice_STPC/)

## Connections

The bus socket on this board is J2.

| Ref | Label on the board | What it carries |
| --- | --- | --- |
| J1 | (none) | motor supply in, 12-24 V, up to 6 A for all four cards: **pin 1 VM_IN (+)**, pin 2 GND. Pin 1 is the rounded-square pad. |
| J3 | PCIE-036-02-X-D-TH | stepper card 0: STEP0, DIR0, CS0 |
| J4 | PCIE-036-02-X-D-TH | stepper card 1: STEP1, DIR1, CS1 |
| J5 | PCIE-036-02-X-D-TH | stepper card 2: STEP2, DIR2, CS2 |
| J6 | PCIE-036-02-X-D-TH | stepper card 3: STEP3, DIR3, CS3 |

J3 is nearest the Pico and J6 nearest the top edge. Every card socket also carries
VM (the switched motor supply), +3V3, GND, the shared SPI bus (SCLK, COPI, CIPO),
the cards' I2C (SDA, SCL) and the shared nFAULT line. The motors connect to the
cards, not to this board.

## Pico pin map

| Pin | GPIO | Net | Purpose |
| --- | --- | --- | --- |
| 1 | GPIO0 | ESTOP_MCU | e-stop input (buffered bus e-stop), LOW = stop |
| 2 | GPIO1 | LED | WS2812B status LED |
| 4, 5, 6 | GPIO2-4 | SCLK, COPI, CIPO | SPI to the card sockets |
| 7 | GPIO5 | MOT_FLT | U2 fault, LOW while the motor supply is latched off |
| 9, 10 | GPIO6, GPIO7 | SDA, SCL | I2C to the card sockets |
| 11, 12, 14, 15 | GPIO8-11 | STEP3, STEP2, STEP1, STEP0 | step pulses |
| 16, 17, 19, 20 | GPIO12-15 | DIR0, DIR1, DIR2, DIR3 | directions |
| 21, 22, 24, 25 | GPIO16-19 | CS3, CS2, CS1, CS0 | card chip selects |
| 26, 27 | GPIO20, GPIO21 | I2C0 SDA, SCL | bus I2C, through JP2 and JP1 |
| 29 | GPIO22 | INT | bus INT, through JP3 |
| 31 | GPIO26 | SYNC | bus SYNC, through JP4 |
| 32 | GPIO27 | nFAULT | the cards' DRV8825 fault line (R2 pull-up) |
| 34 | GPIO28 (ADC2) | MOT_IMON | motor supply current, 0.50 V/A |

## Status

- Built: not yet built. The silkscreen title reads
  `BREAD Slice / Stepper / SLC_STPC / R2 11-2026`.
- Tested: no bench records yet.
- Known issues:
  [#6](https://github.com/feastorg/Slice_STPC/issues/6) (the rest of the
  template fix pack).

## Use

Firmware: none yet; `firmware/` holds a placeholder. Firmware must read the
e-stop (GPIO0 on the Pico) with no internal pull-up, as
[Slice firmware](https://github.com/feastorg/bread-infra/blob/main/spec/slice/firmware.md#e-stop-input)
requires of a G3 board.

- Motor supply: 12-24 V on J1, up to 6 A total for the four cards. Q1 blocks a
  reversed supply. U2 turns on above 9.6 V and off below 8.9 V.
- A fault (over-current, over-voltage) latches the motor supply off until the
  e-stop or the power is cycled; GPIO5 reads LOW while latched.
- The bus jumpers JP1-JP4 are bridged by default; cut one to isolate that bus
  line from the Pico.

### E-stop

The motor supply is on only while the bus e-stop (J2 pin 6) is high, whatever
the firmware does. The line passes R1 (1 k) to a 100 k pull-down (R11), so an
unwired line reads low, and an SN74LVC1G17 buffer (U3) on +3V3 drives U2's SHDN
directly and GPIO0 through R10 (1 k). The Pico only reads the line; it cannot
hold the motor supply on. If the 3.3 V rail is down, U3's output floats and R7
(47 k) holds SHDN off.

Cutting the motor supply also drops the motors' holding torque: a load that
gravity or a spring can move will move at an e-stop.

JP5 (BENCH, on the back, open by default, marked OPEN IN LOAF) pulls the line
high through R12 (10 k) for use off the Loaf; leave it open in a Loaf.
