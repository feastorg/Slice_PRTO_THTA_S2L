# Prototyping Slice — THT Array (PRTO_THTA)

A prototyping slice, made as a protoboard in the Slice form factor: a
socketed Arduino Nano on the slice core, a grid of plated through-hole
pads at 2.54 mm, unconnected but for two GND columns, for circuits built by hand, and header holes
beside it that bring out D6–D13, A0–A7, RESET, AREF and the supply rails.

**Board:** S, 70 × 100 mm · **MCU:** Arduino Nano, socketed ·
**Generation:** G3 · details in [`slice.yaml`](slice.yaml)

**Site:** [schematic, board renders, fab outputs and case](https://feastorg.github.io/hardware/Slice_PRTO_THTA_S2L/)

## Connections

J1-J11 are 2.54 mm header holes, marked on the silkscreen. The board comes with no
header in them: solder wires in, or fit pins or sockets to suit the circuit.
Straight pins are Sullins PRPC0nnSAAN-RC, with nn the number of pins
(PRPC008SAAN-RC for J4).

| Ref | Label on the board | What it carries |
| --- | --- | --- |
| J9 | PGND | bus power ground (GNDPWR), all 6 pins |
| J6 | +12V, 12V 1.2A | bus +12V through the resettable fuse F1, all 6 pins, 1.2 A in all |
| J4 | I/O, D6–D13 | pin 1 D6 through pin 8 D13; D11–D13 are MOSI, MISO, SCK |
| J7 | +5V | +5V from the slice's buck, all 8 pins |
| J10 | GND | logic ground, all 8 pins |
| J2 | ~RESET | pin 1 Nano ~RESET, pin 2 GND |
| J5 | A0–A7 | pin 1 A0 through pin 8 A7; A4 and A5 are I2C SDA and SCL |
| J8 | +5V | +5V, all 8 pins |
| J11 | GND | logic ground, all 8 pins |
| J1 | AREF / GND | pin 1 Nano AREF, pin 2 GND |
| J3 | 3V3 / GND | pin 1 the Nano's 3.3 V output, pin 2 GND |

The Nano's 3V3 pin gives 50 mA at most, from its FT232RL (Arduino A000005
datasheet, power tree). Use the +5V headers and your own regulator for more.

**Two columns of the grid are logic ground:** the ones in the boxes marked GND, 14
pads each. Every other grid pad stands alone. **30 V DC at most, never mains:** the ground plane
passes 0.25 mm from the bare pads. The GND pads join the ground plane
without thermal relief, so they need a hot iron and a few seconds more.

## Nano pin map

| Pin | Net | Purpose |
| --- | --- | --- |
| D2 | ESTOP | E-stop input, LOW = stop, through the buffer U2 |
| D3 | INT | bus INT, through JP3 |
| D4 | SYNC | bus SYNC, through JP4 |
| D5 | LED | status LED (WS2812B, D1) |
| D6–D13 | D6–D13 | J4 |
| A0–A7 | A0–A7 | J5 |
| A4, A5 | I2C_DAT, I2C_CLK | bus I2C, through JP2 and JP1; also on J5 |

**D2 is the stack's e-stop. Never make it an output and never switch its pull-up on. Do not run
example sketches that use pins 2 to 5:** D3, D4 and D5 are INT, SYNC and the status LED.
U2 keeps such a sketch from holding the other Slices at run, but this Slice would no longer see a stop.

**A4 and A5 are the whole stack's I2C.** Remove a module's own pull-ups, or cut JP1 and JP2 and use the
Nano as that module's controller only.

## Status

- Built: not yet built. The silkscreen title reads "BREAD Slice /
  Prototyping / THT Array / SLC_PRTO_THTA / G3 r1 12-2026".
- Hand parts: A1 (Arduino A000005) in two 1x15 2.54 mm female headers (Sullins PPTC151LFBN-RC or
  equal), D1 and J12 (Sullins PPTC101LGBN-RC). JLC places the other 16 parts, all on the back.
- Not fitted: D2, C5 and C6, which feed +12V to the Nano's own regulator (build
  option B on the schematic). The buck makes the +5V.
- Assembly: snap the JLC panel's rails off and sand the edge before soldering
  the hand parts; a break-off tab sits partly in front of D1.
- Tested: none recorded.
- Known issues: none open.

## Use

**Fit the Loaf's printed guide, supply off, and check that pin 1 meets pin 1.** One pin off puts 12 V
on the bus lines.

**USB does not feed the Loaf.** On USB alone, everything on this Slice's +5V runs from the PC's
port. The Nano's own fuse is 500 mA. D3 keeps USB off the +12V bus, apart from its leakage
(B340A: 0.5 mA at most at 25 °C, 20 mA at 100 °C), and the buck stays off until the bus has 7 to 8 V.

**Draw 1.2 A at most from J6.** F1 (PTTC SMD1812P200TF/16) holds 2 A at 23 °C and 1.45 A at 70 °C, and trips at
3.5 A.

A short here takes the 12 V of the whole stack down until F1 trips, which takes seconds, and with a small
supply it may never trip. The other Slices then start again by themselves. Press the stop and switch the
Loaf off before you clear the short.

JP1-JP4 are solder jumpers that connect the Nano to the bus, bridged as made:

| Jumper | Bus line | Nano pin |
| --- | --- | --- |
| JP1 | I2C SCL | A5 |
| JP2 | I2C SDA | A4 |
| JP3 | INT | D3 |
| JP4 | SYNC | D4 |

Cut a jumper to free its Nano pin for other use.

Firmware: only a bench test sketch, a PlatformIO project in `firmware/`. Once a
second it prints the e-stop input on serial and shows it on the status LED, for the
steps of [`docs/testing.md`](docs/testing.md). It has not run on hardware.
Your own sketch must read the e-stop (D2) with no
internal pull-up, as [Slice firmware](https://github.com/feastorg/bread-infra/blob/main/spec/slice/firmware.md#e-stop-input)
requires of a G3 board.

---

<div align="center">
  <p>
    <img src="https://img.shields.io/badge/Developed_by-UWO--FAST--et--al-orange" alt="Developed by UWO-FAST et al.">
    <img src="https://img.shields.io/badge/Powered_by-Open_Source-blue" alt="Powered by Open Source">
  </p>
</div>
