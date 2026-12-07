# Prototyping Slice — THT Array (PRTO_THTA)

A prototyping slice, made as a protoboard in the Slice form factor: a
socketed Arduino Nano on the slice core, a grid of unconnected plated
through-hole pads at 2.54 mm for circuits built by hand, and pin headers
that bring out every Nano pin and supply rail beside it.

**Board:** S, 70 × 100 mm · **MCU:** Arduino Nano, socketed ·
**Generation:** G3 · details in [`slice.yaml`](slice.yaml)

**Site:** [schematic, board renders, fab outputs and case](https://feastorg.github.io/Slice_PRTO_THTA_S2L/)

## Connections

Every header is a 2.54 mm pin header, marked on the silkscreen.

| Ref | Label on the board | What it carries |
| --- | --- | --- |
| J9 | +12V (wrong, see below) | bus power ground (GNDPWR), all 6 pins |
| J6 | PGND (wrong, see below) | bus +12V, all 6 pins |
| J4 | I/O, D6–D13 | pin 1 D6 through pin 8 D13; D11–D13 are MOSI, MISO, SCK |
| J7 | +5V | +5V from the slice's buck, all 8 pins |
| J10 | GND | logic ground, all 8 pins |
| J2 | ~RESET | pin 1 Nano ~RESET, pin 2 GND |
| J5 | A0–A7 | pin 1 A0 through pin 8 A7; A4 and A5 are I2C SDA and SCL |
| J8 | +5V | +5V, all 8 pins |
| J11 | GND | logic ground, all 8 pins |
| J1 | AREF / GND | pin 1 Nano AREF, pin 2 GND |
| J3 | 3V3 / GND | pin 1 the Nano's 3.3 V output, pin 2 GND |

**The +12V and PGND silk labels are swapped.** The row nearer the pad
grid (J9) is power ground; the row below it, nearer SW1 (J6), is +12V.
The silkscreen marks them the other way round. Check with a meter before
powering a circuit from either row.

## Nano pin map

| Pin | Net | Purpose |
| --- | --- | --- |
| D2 | ESTOP | E-stop input, LOW = stop (1 kΩ in series, 100 kΩ to GND) |
| D3 | INT | bus INT, through SW1 |
| D4 | SYNC | bus SYNC, through SW1 |
| D5 | LED | status LED (WS2812B, D1) |
| D6–D13 | D6–D13 | J4 |
| A0–A7 | A0–A7 | J5 |
| A4, A5 | I2C_DAT, I2C_CLK | bus I2C, through SW1; also on J5 |

## Status

- Built: not yet built. The silkscreen title reads "BREAD Slice / Headers /
  Proto / SLC_PRTO_head. / R3 05-2025".
- Tested: none recorded.
- Known issues: [#11](https://github.com/feastorg/Slice_PRTO_THTA_S2L/issues/11)
  (core v1 follow-ups: D2's value, the silk title, the prototype-header
  exception), [#7](https://github.com/feastorg/Slice_PRTO_THTA_S2L/issues/7)
  (the template fix pack), and the swapped +12V and PGND labels above,
  which no issue tracks yet.

## Use

SW1 connects the Nano to the bus. Each switch closes one link:

| Switch | Bus line | Nano pin |
| --- | --- | --- |
| 1 | SYNC | D4 |
| 2 | INT | D3 |
| 3 | I2C SDA | A4 |
| 4 | I2C SCL | A5 |

Open a switch to free its Nano pin for other use.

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
