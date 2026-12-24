---
title: "Architecture Overview"
description: "How the THT array prototyping slice is built: the slice core and what it adds."
---

The connectors, the pin map and the limits are in the
[README](https://github.com/feastorg/Slice_PRTO_THTA_S2L#readme).

## The slice core

- **Supply:** +12V from the bus to +5V through U1, an AP63205 buck. It feeds the
  Nano through its 5V pin, and the status LED D1.
- **Grounds:** the bus ground (GNDPWR) and the logic ground (GND) meet only at NT1,
  beside the buck.
- **E-stop:** the bus line reaches D2 through R1 (1 kΩ). R2 (100 kΩ) pulls D2 low,
  so an open line reads stop. Nothing on the board acts on it by itself: the
  sketch must, and so must any circuit you add that can move, heat or switch.
- **Bus:** I2C (A4, A5), INT (D3) and SYNC (D4) go to the bus socket through the solder
  jumpers JP1-JP4.

## What this board adds

- A grid of plated 1.0 mm holes at 2.54 mm. Two columns of 14 are GND.
- J1-J11, header holes for the Nano's pins, +5V, 3V3, +12V, GND and the bus ground.
- Build option B, not fitted: D2, C5 and C6 feed +12V to the Nano's own regulator,
  which then makes the +5V (about 100 mA at most). Leave out U1, L1 and C1-C4 with
  it: never fit both.
