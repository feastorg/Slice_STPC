---
title: "Architecture Overview"
description: "High-level architecture: electrical, firmware, and mechanical design notes."
---

Overview of the electrical, firmware, and mechanical design of this Slice.

## 🧠 Purpose

<!-- Briefly describe the function of the Slice -->

This Slice drives four stepper motors from StepStick driver modules for BREADS-compatible systems.

## 🔌 Interfaces

| Signal | Connector | Direction | Voltage | Notes |
| ------ | --------- | --------- | ------- | ----- |
| ...    | ...       | ...       | ...     | ...   |

## 🪛 MCU Pin Mapping

| MCU Pin | Function | Net | Notes |
| ------- | -------- | --- | ----- |
| ...     | ...      | ... | ...   |

### DUMP

- Supported MCU Dev Boards:
  - Raspberry Pi Pico (RP2040)
  - Raspberry Pi Pico W (RP2040)
  - Raspberry Pi Pico 2 (RP2350)
  - Raspberry Pi Pico 2 W (RP2350)
## 🔋 Power Domains

- Logic power: the bus 12 V feeds the AP63205 buck (5 V); the slice 5 V enters the
  Pico's VSYS through D2, and the Pico's 3.3 V feeds the four driver sockets' logic. The
  Pico's VBUS is left unconnected.
- Motor power (VM): 12-24 V nominal on J1, up to 4 A for all four axes. Q1 blocks
  reverse polarity; U2, a TPS26631 eFuse, switches VM, limits it to 4.5 A (9 A for 25 ms once up), cuts it
  off above 27.6 V (latch-off on a fault) and soft-starts it, while GPIO3 (VM_EN) is high. The e-stop turns
  the drivers off through their shared ENABLE, not the motor supply. U2 reports a fault on GPIO5 and its current on GPIO28/ADC2
  (0.31 V/A).
- The WS2812B runs from 5 V with 3.3 V data from GPIO1; its datasheet asks for
  3.5 V on DIN, so the LED works with less margin than specified. This is a
  known, accepted limit.

## 🧩 Mechanical

- Mounting pattern: ...
- Dimensions: ...
- Notes: ...

---

<!-- Optional: Add block diagrams or images under docs/assets/ -->
