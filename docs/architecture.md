---
title: "Architecture Overview"
description: "High-level architecture: electrical, firmware, and mechanical design notes."
---

Overview of the electrical, firmware, and mechanical design of this Slice.

## 🧠 Purpose

This Slice drives four stepper motors from StepStick driver modules for BREADS-compatible systems.

## 🔌 Interfaces and pin map

The [README](../README.md) lists the connectors, the AUX header and the Pico's pins. The board is
drawn for the Raspberry Pi Pico (RP2040).

## 🔋 Power Domains

- Logic power: the bus 12 V feeds the AP63205 buck (5 V); the slice 5 V enters the
  Pico's VSYS through D2, and the Pico's 3.3 V feeds the four driver sockets' logic. The
  Pico's VBUS is left unconnected.
- Motor power (VM): 12-24 V nominal on J1, up to 4 A for all four axes. Q1 blocks
  reverse polarity while the supply's negative is separate from the Loaf's; U2, a TPS26631 eFuse, switches VM, limits it to 4.5 A, cuts it
  off above 27.6 V, latches off on an over-current and soft-starts it, while GPIO3 (VM_EN) is high. The e-stop turns
  the drivers off through their shared ENABLE, not the motor supply. U2 reports a fault on GPIO5 and its current on GPIO28/ADC2
  (0.31 V/A).
- The WS2812B runs from 5 V with 3.3 V data from GPIO0 through R59 (430 Ω); the 4020 part's datasheet
  asks for at least 2.7 V on DIN.

## 🧩 Mechanical

Size L, 100 × 145 mm. [`slice.yaml`](../slice.yaml) holds the case and panel data.
