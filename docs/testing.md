---
title: "Testing"
description: "First power-up and results."
---

# Testing

The board is not built, so nothing has been measured. If a step fails, switch off, do what it says, and
repeat it before you go on.

- **There is no firmware yet** ([#34](https://github.com/feastorg/Slice_STPC/issues/34)). These steps use
  MicroPython's prompt over USB and the few lines in step 6. Load MicroPython for the Pico while it lies
  on the desk.
- **You need** two bench supplies, 12 to 30 V and 3 A, with current limits and output switches: **A** for
  the bus side, **B** for J1. Their minus terminals must not be joined: with both off and nothing
  connected, minus to minus reads open. A meter; an oscilloscope; a thermometer; jumper wires with pins,
  for the socket holes, and two with sockets, for J11; two 1x20 sockets for the Pico (Sullins
  PPTC201LFBN-RC), so that it can come out again; 1 kΩ on two clip leads with a switch, the **stop
  lead**; a second 1 kΩ, 1 W or more, on two wires with pins, the **bleeder**; a 5 A fuse in B's plus
  lead; one to four TMC2209 modules; a clamp; and a bipolar stepper motor for 0.7 A or more, four wires.
  Step 14 needs a Loaf with its e-stop chain, which takes its own 5 V: a Pi, or a third output at 5.0 V,
  limit 20 mA.
- **What can hurt:** when the stop is **released** and GPIO27 is still high, the motors take holding
  current at once, and turn if step pulses still come. The hardware does not remember a stop, and the
  motor supply comes back by itself after a voltage that was too low or too high (step 9). Clamp the
  motor, put nothing on its shaft, and keep fingers, hair and sleeves away. The bus side has no
  protection against reversed polarity. Take rings off, and wear safety glasses. The modules and the
  motor get hot enough to burn.
- **On a Loaf, USB alone keeps the drivers running,** as it feeds +3V3 and the stop line has its own 5 V:
  switching the 12 V off is no stop there. On the bench the stop lead's 5 V goes with A. Do not rely on
  it.
- **Never plug or unplug a module or a motor with the power on.** It can destroy the module.
- **"Switch on"** means: the stop lead open, A, then USB, then B. **"Switch off"** means: `vm.off()`,
  open the stop lead, B off, USB out, A off, and wait until VM reads under 1 V. C12 to C15 can hold it
  for minutes: then put the bleeder from a "VM" hole to the hole beside it, which is GND, until VM is
  under 1 V, and take it out again. With a module in, use an empty socket: all four VM are joined. With
  four modules, hold it across one of the cans.
- **If something smokes, gets hot, or a motor does not stop: B first, at its output switch, then USB,
  then A.**
- **Where to clip.** TP4 is GND, TP1 +12V, TP2 +5V, TP3 +3V3. Oscilloscope ground only on TP4. VM is each
  socket's "VM" corner, or, with a module in, the plus end of the can beside it. With the board's title
  at the top, the sockets are MOTOR 0 top right, 1 top left, 2 lower right, 3 lower left. 2 and 3 are
  turned round.

## Before power

1. **Look.** Lay the board on something that does not conduct. The Pico and the four driver sockets are
   empty.
   - C12 to C15, one beside each socket: the black mark is the minus, and points toward the board's title
     on all four. C5, beside the Pico: the mark points toward the edge with the LED. Turned round, one
     can burst.
   - Q1, and U2 if I soldered it by hand: pin 1 at its mark, no bridges.
   - JP5, on the back at "OPEN IN LOAF", is open and stays open. The jumpers beside the sockets are as
     they came: [TMC2209](../README.md#driver-sockets).
2. **Measure,** meter on ohms. A climbing reading can take a minute.

   | Red lead | Black lead | Good | If not |
   | --- | --- | --- | --- |
   | TP1 (+12V) | TP4 (GND) | climbs above 10 kΩ | near 0: a short near U1 or C1 |
   | TP2 (+5V) | TP4 | climbs above 1 kΩ | near 0: a short near U1, U6, U7 or D1 |
   | TP3 (+3V3) | TP4 | 250 to 400 Ω (calculated: 370, the encoder bias) | near 0: a short near U8 to U13 |
   | U1 pin 1 (back, at `*`), on the pin itself | TP2 | under 1 Ω | open: solder it. Without it +5V follows the 12 V and destroys the Pico |
   | J1 "VM+" | J1 "GND" | climbs above 100 kΩ | near 0: a short at C8 or D3 |
   | a "VM" hole | TP4 | climbs above 10 kΩ | near 0: a short at C12 to C15, D4 or a socket |
   | J1 "VM+" | a "VM" hole | not near 0 | U2 is shorted or bridged |
   | each pin of J3 to J6 | TP4, and the pin beside it | open | a solder bridge at a socket or terminal |

## First power

3. **The bus side.** Pico out, J1 empty. A: minus to J2 pin 1 ("GND", the end toward the board's title),
   plus to J2 pin 2 ("12V"), **limit 0.1 A**. Check the polarity at the wire ends with the meter first.
   Pin 3, beside the plus, is the bus clock: 12 V must not touch it. Set 6 V and switch A on: TP2 stays
   near 0 V. Raise it slowly to 12 V: TP2 comes at 7.2 to 8.1 V and reads 4.9 to 5.1 V, and under 0.05 A
   flows. Lower it: TP2 goes at 6.0 to 7.4 V.
   - Other values: A off, check U1's pin 1, R60, R61 and L1. A at its limit: step 2.
4. **The peak.** Oscilloscope on TP2, single shot, trigger at 5.3 V. A at 12 V, switched on at its output
   switch: no trigger, and TP2 reads 4.9 to 5.1 V. Then the trigger at 2.5 V, and again: it must fire, or
   the first result proves nothing. Above 5.5 V: do not fit the Pico, and check R60, R61 and U1.

## The Pico, USB and 12 V

5. Switch off. Fit the Pico, its USB socket toward the edge with the LED. USB in, A off: TP3 reads 3.2 to
   3.4 V, and TP2 and A's plus lead stay under 1 V, as D2 keeps the USB out of them. Then A on, limit 0.3
   A: TP2 4.9 to 5.1 V, and A shows under 0.15 A (calculated).
   - TP2 rises on USB alone: USB out, and check D2's direction. TP3 missing: check the Pico and step 2.
   - In each driver socket, against TP4: the hole across from "DIR" is GND, the one beside it reads 3.2
     to 3.4 V, the 5th from the hole across from "VM" the same (reset), and "VM" 0 V. Voltage at "VM":
     switch off, and look for bridges.

## Functions

6. Give these lines to the prompt after every start: Ctrl-E, paste, Ctrl-D. Ctrl-C ends a move.

   ```python
   from machine import Pin
   from time import sleep_ms
   vm, en = Pin(3, Pin.OUT, value=0), Pin(27, Pin.OUT, value=0)
   stop, flt = Pin(1, Pin.IN), Pin(5, Pin.IN)
   step, dr = Pin(11, Pin.OUT, value=1), Pin(12, Pin.OUT, value=0)
   uart = Pin(6, Pin.OUT, value=0)
   def turn(n):
       for i in range(n):
           if not stop.value():
               print("STOP", i); break
           step.off(); step.on(); sleep_ms(1)
   ```

   `turn(n)` makes n steps and ends, so nothing goes on turning by itself. **But if the program stops or
   hangs, or Ctrl-C ends it, the motor keeps its holding current, and gets warm.** Only `en.off()`, the
   stop lead or B takes that away. A lost USB link does not end a move while A is on. Never call `turn`
   in a loop: after a stop the next one would start by itself on release. GPIO1 stays an input.

   `uart` low holds the modules' PDN_UART pin low. A TMC2209 then lowers its holding current by itself, to
   about half within about a second of the last step (53 % by default: TMC2209 data sheet, Rev. 1.09,
   sections 1.7, 3.4 and 5.1). This holds for a TMC2209 whose UART pin is joined to the UART jumper: see the
   [README](../README.md#driver-sockets). On other modules the line moves SPREAD or MS3 instead, or nothing.
7. **The hardware stop.** Switch off, clip the stop lead, open, from TP2 to J2 pin 6 ("ESTOP"), J1 empty.
   Switch on. Read the hole across from "VM" (enable, HIGH = off) in each socket.
   - `en.on()`: still 3.2 to 3.4 V, and `stop.value()` is 0. Close the stop lead: under 0.2 V, and
     `stop.value()` is 1. Open it: 3.2 to 3.4 V again. Close it again: **it goes low by itself.**
     `en.off()`: high.
   - Low with the lead open: the stop does not work. Check U3 and Q3, and fit no module. Never low: J2
     pin 6 should read about 4.9 V; then check Q3 and Q4.
8. **The motor supply.** Switch off, sockets empty. B: minus to J1 "GND" first, then plus to "VM+", 12 V,
   limit **0.6 A**, polarity checked at the wire ends. Switch on: "VM" stays under 1 V. `vm.on()`: "VM"
   follows B within 0.2 V, `flt.value()` is 1, and B shows under 0.02 A. `vm.off()`: "VM" falls slowly.
   - "VM" is there without `vm.on()`: check R7, R20 and U2. It never comes: check Q1, U2 and R3 to R5.
9. **The voltage limits.** Sockets still empty: a module may not survive this. Switch off, put the
   bleeder from a "VM" hole to the GND hole beside it, and leave it there for this step: without it the
   capacitors hold VM up and U2 reports a fault at once. Switch on, `vm.on()`. Lower B slowly: "VM" is
   cut off at 9.3 to 8.5 V, `flt.value()` is 0, and it comes back at 9.2 to 9.9 V on the way up. Then
   raise B slowly from 24 V: "VM" is cut off at 26.5 to 28.7 V, and `flt.value()` is 0. Lower B again: at
   27.0 to 24.6 V **it comes back by itself** (all from the TPS2663 sheet and the parts' tolerances).
   - Still on at 29 V: B down at once. D4 conducts from there. Check R53, R54 and U2. In both cases
     switch off, set B back to 12 V, and **take the bleeder out**.
10. **The connectors.** B off, A and USB on. Both ends of F1 to F4 read 4.9 to 5.1 V, and so does J11
    pin 1. J11 pins 11 to 14 read 3.2 to 3.4 V. A wire with sockets from pin 15 (GND) to each of them in
    turn: C26, C27, C28 and C29 fall to 0 V, only one at a time. Keep the wire off pin 1.

## A motor

11. **One module, its current limit.** Read the module's own page: its pin map, its enable level, and its
    formula for the current. Switch off, VM under 1 V. Fit it in MOTOR 0's socket, **its VM at "VM" and
    its DIR at "DIR"**: turned round it also fits, and is destroyed. Nothing on J3. **B stays off,** and
    with USB and A on set the limit to 0.3 A rms where the module's page says, against TP4, with a
    plastic screwdriver if you have one. If that point stays at 0 V, the module makes the voltage from
    VM: then set it after the next line.
    - B on, limit **0.6 A**, `vm.on()`, stop lead open: B shows under 0.05 A after the first moment.
    - B stays at its limit: B off, and look at the module's direction.
12. **The motor.** Switch off. Find its two coils with the meter: each pair reads a few ohms, and from
    one pair to the other it is open. One coil to "1A" and "1B", the other to "2A" and "2B" of MOTOR 0
    (J3). B's limit 1 A. Switch on, stop lead open.
    - `vm.on()`, `en.on()`: the shaft is free. Close the stop lead: it holds. It may twitch, and must not
      turn.
    - `turn(1600)`: one turn of a 1.8° motor in about 2 s, as a TMC2209 makes 8 microsteps with both
      address jumpers open (data sheet, section 3.4). `dr.on()`, `turn(1600)`: back to the mark.
      `dr.off()`. A second after the move the shaft resists less: that is the lower holding current.
    - It hums or shakes: one coil is split between the pairs. Switch off, and measure again.
13. **Stop the motor.** `turn(20000)`, and open the stop lead: it stops, the shaft is free, and `STOP`
    appears. A vertical axis would drop here. Close the lead: **it holds again by itself, and does not
    turn** until a new command. If it turns: open the lead, and check the lines of step 6.
    - `turn(20000)`, then Ctrl-C: it stops and holds, as after a hang. Open the stop lead: free. Close
      it: it holds, and does not turn.
    - `turn(20000)`, then take USB out: A feeds the Pico, so it finishes its steps. A off: the shaft is
      free, and VM goes off. A on: nothing holds or turns. If anything does: B off.
    - Switch off. The other three sockets the same way, steps 11 to 13. For `step` and `dr` take GPIO10
      and 13 (MOTOR 1), 9 and 14 (MOTOR 2), 8 and 15 (MOTOR 3). The address jumpers also set the
      microsteps (same section; a TMC2208 has another table), so these motors turn more slowly, and step
      12's one turn takes more steps:

      | Socket | Microsteps | One turn | It takes about | `turn(20000)` makes |
      | --- | --- | --- | --- | --- |
      | MOTOR 0 | 8 | `turn(1600)` | 2 s | 12.5 turns |
      | MOTOR 1 | 32 | `turn(6400)` | 7 s | 3.1 turns |
      | MOTOR 2 | 64 | `turn(12800)` | 14 s | 1.6 turns |
      | MOTOR 3 | 16 | `turn(3200)` | 3.5 s | 6.3 turns |

      Another number of turns: check that socket's MS1 and MS2 jumpers and the module's page.
14. **On a Loaf** with its
    [e-stop](https://github.com/feastorg/Loaf_x004/blob/main/docs/controller-wiring/index.md#e-stop)
    wired and no other Slice in it. Switch off, and take A's wires and the stop lead off. JP5 is open. B
    stays on J1, its minus nowhere else: joined to the Loaf's, the bus ground carries motor current. Seat
    the Slice with the Loaf off and its stop pressed. A, 12 V, limit 1 A, now feeds the Loaf. Loaf on,
    USB in, the lines of step 6, B on, `vm.on()`, `en.on()`: the shaft is free. Release the stop: it
    holds, and does not turn. `turn(20000)`, press the stop: free. Release it: it holds only. If it holds
    with the stop pressed: B off, and look at JP5. In both cases `vm.off()`, press the stop, B off, USB
    out, Loaf off, and wait until VM reads under 1 V.

## At its limits

15. **0.7 A.** Back on the bench as in step 12, A's polarity checked with the meter again. Set the limit to
    0.7 A rms as in step 11, B's limit 2 A. Give `uart.on()` after the lines of step 6: a TMC2209 then keeps
    its full holding current, as it also does with a UART line at rest. `turn(1700000)` runs for about 30
    minutes, and the stop lead or Ctrl-C ends it. Then hold for 30 minutes. Stay beside it. Read the
    module's chip, U2 and the motor after 5, 15 and 30 minutes. **Open the stop lead at 100 °C on the chip
    or U2,** my own limit. Then fit a heatsink, or set less current. With more modules and motors: hold them
    all at once, and turn one. B stays under 4 A.
16. **24 V.** Only if the module's page allows 28 V or more: the chip works up to 29 V, and 32 V is its
    absolute maximum with a motor (data sheet, sections 19 and 20.1), but the module's own capacitors may be
    rated for less. Switch off. B's wires off J1, set it to 24.0
    V on the meter, limit 1 A, output off. Then minus first, plus second. The motor stays on MOTOR 0.
    Switch on, `vm.on()`, `en.on()`, close the stop lead. `turn(600000)`, ten minutes: the chip stays
    below 100 °C, and VM, **on the oscilloscope**, stays under 25 V when the motor stops. Open the stop
    lead: the shaft is free. Then switch off, take everything off, and set B back to 12 V before anything
    else is connected.

**A board that passes this page is still not ready for** four motors at full load if you had only one, a
load that drives its motor, fast ramps, external drivers on J11, the TMC2209's settings over UART, or
running unattended: there is no firmware and no watchdog. Also not tested: D1, INT, SYNC and I2C, and the
encoder ports, which the
[stepper-encoder](https://github.com/feastorg/stepper-encoder/blob/main/docs/testing.md) needs.

## Results

| What | Expected | Read | Date |
| --- | --- | --- | --- |
| Board number, MicroPython version, module, instruments | | | |
| 3: +5V comes, reads, goes | 7.2 to 8.1 V, 4.9 to 5.1 V, 6.0 to 7.4 V | | |
| 4: peak on +5V | under 5.5 V | | |
| 5: +3V3 / +5V on USB alone | 3.2 to 3.4 V / under 1 V | | |
| 9: VM goes, comes / is cut off, comes back | 8.5 to 9.3 V, 9.2 to 9.9 V / 26.5 to 28.7 V, 24.6 to 27.0 V | | |
| 11, 15: current limit, sockets 0 to 3 | 0.3 A rms, then 0.7 A rms | | |
| 12, 13: steps for one turn, sockets 0 to 3 | 1600, 6400, 12800, 3200 | | |
| 15: hottest chip, U2 | below 100 °C | | |
| 16: chip / highest VM at 24 V | below 100 °C / under 25 V | | |
| 7, 8, 10, 12, 13 and 14: as written | yes | | |
