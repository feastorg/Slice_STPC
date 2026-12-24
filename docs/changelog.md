---
title: "Changelog"
description: "Changes by board revision."
---

## G3 r3

- D3 is bidirectional (SMBJ30CA): a reversed motor supply would have burnt the r2 part.
- J3-J6 are turned round so that the wire openings face the board edge. Each hole keeps its wire,
  and the pin numbers reverse: pin 1 is now 1B.
- D4 (SMBJ26A) on VM catches the energy of a short motor stop.
- C36 (100 nF) sits at U2's output pins.
- D2 is a 1 A Schottky (1N5819HW-7-F): the r2 part (BAT54WS) was rated 100 mA and feeds the Pico
  and all of +3V3.
- R55-R58 (15 k) pull each socket's RST up to 3.3 V.
- The sockets are marked VM and DIR, and the jumper labels no longer run together.
- The holes of A3-A6 go from 0.8 to 1.02 mm, for the sockets' tails, and those of J3-J6 from 1.1 to 1.2 mm.

## G3 r2

- Released as `g3-r2`.
