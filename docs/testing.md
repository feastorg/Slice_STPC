---
title: "Testing Instructions"
description: "Bring-up checks for this Slice."
---

No board is built yet, so no result is recorded here.

## Before power

1. Check that the wire openings of J1 and J3-J6 face the board edge, before soldering them.
2. Check the polarity of C12-C15, D1 and D4 (cathode band to VM), and pin 1 of U2 and Q1.
3. Measure each test point to TP4 (GND): TP1 (+12V), TP2 (+5V), TP3 (+3V3). None may be a short.
4. Measure J1 pin 1 to pin 2: not a short.
5. Leave the driver sockets empty.

## Logic supply

1. Feed 12 V to the bus socket J2, current-limited. The board makes its own 5 V: do not feed 5 V in.
2. Measure TP1 12 V, TP2 5 V and TP3 3.3 V.
3. Measure pin 13 (RST) of each socket: 3.3 V.
4. Raise the bus from 0 V: +5V comes on between 7.1 and 8.2 V. Lower it: +5V goes off between
   7.4 and 5.9 V. Then, with this Slice alone on the Loaf and nothing on its outputs, step
   the bus from 4.6 V to 12 V, with an oscilloscope on +5V. The peak stays under 5.5 V.

## Motor supply

1. Feed 12 V to J1, limited to 0.5 A. With GPIO3 low, VM (pin 8 of a socket) stays off.
2. Drive GPIO3 high: VM follows J1, and GPIO5 reads HIGH.
3. Turn everything off and fit the driver modules, VM and DIR marks matched.
4. Set each module's current limit before you connect a motor, and never plug a motor in or out
   while VM is on.

The encoder clock test is [#30](https://github.com/feastorg/Slice_STPC/issues/30).
