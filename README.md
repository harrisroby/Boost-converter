# Boost Converter (XL6009)

Adjustable boost (step-up) DC-DC converter PCB designed in KiCad 10, built around the XL6009 regulator.

## Specifications

| Parameter | Value |
|---|---|
| Regulator | XL6009 |
| Input voltage | 5 V to 32 V (per XL6009 datasheet) |
| Output voltage | Adjustable with RV1 (50K trimmer) |
| Recommended max output | 35 V |
| Max output current | Depends on input and output voltage (not yet tested) |
| Board | 2-layer PCB |

## Output voltage

The output voltage is set by the feedback divider (RV1 and R1):

Vout = 1.25 x (1 + RV1 / R1), with R1 = 1 kOhm

For example, RV1 at 10 kOhm gives about 13.75 V.

**Warning:** At the pot's maximum (50 kOhm) the formula gives about 63.75 V. That is far above the limits of the XL6009, the SS34 diode (40 V) and the 50 V capacitors. Set the output with a multimeter before connecting any load, and never exceed 35 V. The output is always at least equal to the input.

## Repository contents

- `boost converter.kicad_sch`: schematic
- `boost converter.kicad_pcb`: PCB layout
- `boost converter.kicad_pro`: KiCad project file
- `gerbers/`: Gerber and drill files for manufacturing

## Ordering the board

1. Zip the contents of the `gerbers` folder.
2. Upload the zip to a PCB manufacturer such as JLCPCB or PCBWay.
3. Choose a 2-layer board and order.

## Opening the project

Open `boost converter.kicad_pro` in KiCad 10 or newer.

## Status

Design checks (ERC and DRC) pass with 0 errors. The board has not been tested yet.
