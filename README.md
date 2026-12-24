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
| J6 | +12V | bus +12V, all 6 pins |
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
pads each. Every other grid pad stands alone. The GND pads join the ground plane
without thermal relief, so they need a hot iron and a few seconds more.

## Nano pin map

| Pin | Net | Purpose |
| --- | --- | --- |
| D2 | ESTOP | E-stop input, LOW = stop (1 kΩ in series, 100 kΩ to GND) |
| D3 | INT | bus INT, through JP3 |
| D4 | SYNC | bus SYNC, through JP4 |
| D5 | LED | status LED (WS2812B, D1) |
| D6–D13 | D6–D13 | J4 |
| A0–A7 | A0–A7 | J5 |
| A4, A5 | I2C_DAT, I2C_CLK | bus I2C, through JP2 and JP1; also on J5 |

## Status

- Built: not yet built. The silkscreen title reads "BREAD Slice /
  Prototyping / THT Array / SLC_PRTO_THTA / G3 r1 12-2026".
- Hand parts: A1 (Arduino A000005), D1 and J12 (Sullins PPTC101LGBN-RC).
- Not fitted: D2, C5 and C6, which feed +12V to the Nano's own regulator (build
  option B on the schematic). The buck makes the +5V.
- Assembly: snap the JLC panel's rails off and sand the edge before soldering
  the hand parts; a break-off tab sits partly in front of D1.
- Tested: none recorded.
- Known issues: none open.

## Use

**Do not plug USB into a Slice that sits in an unpowered Loaf.** USB feeds the
Nano's +5V. From there current runs back through the buck (L1, then U1's
internal switch) onto the +12V bus, at about 4 V by calculation. Every Slice in
the Loaf shares that bus, so one laptop port may try to power them all. Power
the Loaf first, or take the Slice out.

JP1-JP4 are solder jumpers that connect the Nano to the bus, bridged as made:

| Jumper | Bus line | Nano pin |
| --- | --- | --- |
| JP1 | I2C SCL | A5 |
| JP2 | I2C SDA | A4 |
| JP3 | INT | D3 |
| JP4 | SYNC | D4 |

Cut a jumper to free its Nano pin for other use.

Firmware: none yet. A sketch for this board reads the e-stop (D2) with no
internal pull-up, as [Slice firmware](https://github.com/feastorg/bread-infra/blob/main/spec/slice/firmware.md#e-stop-input)
requires of a G3 board.

---

<div align="center">
  <p>
    <img src="https://img.shields.io/badge/Developed_by-UWO--FAST--et--al-orange" alt="Developed by UWO-FAST et al.">
    <img src="https://img.shields.io/badge/Powered_by-Open_Source-blue" alt="Powered by Open Source">
  </p>
</div>
