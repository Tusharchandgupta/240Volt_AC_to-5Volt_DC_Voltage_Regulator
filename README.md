# 240 V AC to 5 V DC Voltage Regulators

This repository contains two KiCad PCB designs that convert mains AC voltage into a regulated 5 V DC output:

1. **Transformer-based supply**: a safer isolated design using a 240 V AC to 9 V AC transformer.
2. **Transformerless SMPS-based supply**: a compact mains-connected design that is not isolated and has no safe ground reference.

Both projects are intended for educational and electronics-prototyping use. The transformer-based design is the safer choice for learning and general low-voltage applications.

![Transformer-based PCB](%28TRANSFORMER%20BASED%29/Project_Pictures/Screenshot%202026-12-27%20021850.png)

## Safety warning

**Mains-voltage circuits can cause severe electric shock, fire, or death.** Do not build or energize these circuits unless you understand mains wiring, isolation, creepage and clearance, fuse selection, enclosure requirements, and safe PCB layout practices.

- De-energize and unplug the circuit before touching or measuring it.
- Use an isolation transformer and a properly enclosed enclosure when testing.
- Do not use the transformerless design anywhere a user or external device can touch the 5 V output.
- The transformerless design can place low-voltage parts at mains potential.
- Never connect a transformerless supply directly to an oscilloscope, USB cable, computer, or mains-referenced test equipment unless the test setup is fully isolated.
- Add appropriately rated fusing, strain relief, insulation, and a flame-retardant enclosure for a final implementation.

## Transformer-based design

The isolated implementation rectifies and regulates the low-voltage AC supplied by a step-down transformer.

### Circuit overview

- **AC input:** 240 V AC mains through a screw terminal
- **Transformer:** T1, 240 V primary / 9 V secondary, 500 mA
- **Rectification:** D1-D4, 1N4007 bridge rectifier arrangement
- **Output filtering:** C1, 2200 uF, 25 V
- **Additional filtering:** C2, 100 nF, 50 V; C3, 330 nF, 50 V
- **Regulator:** U1, L7805
- **Output indicator:** D5 red LED with R1, 560 ohm
- **DC output:** 5 V through J2

### Transformer-based files

| File | Description |
| --- | --- |
| [`(TRANSFORMER BASED)/VOLATGE REGULATOR.kicad_sch`](%28TRANSFORMER%20BASED%29/VOLATGE%20REGULATOR.kicad_sch) | KiCad schematic |
| [`(TRANSFORMER BASED)/VOLATGE REGULATOR.kicad_pcb`](%28TRANSFORMER%20BASED%29/VOLATGE%20REGULATOR.kicad_pcb) | KiCad PCB layout |
| [`(TRANSFORMER BASED)/240 VOLT AC TO 5 VOLT DC SCHEMATIC.pdf`](%28TRANSFORMER%20BASED%29/240%20VOLT%20AC%20TO%205%20VOLT%20DC%20SCHEMATIC.pdf) | Schematic PDF |
| [`(TRANSFORMER BASED)/Project_Pictures/`](%28TRANSFORMER%20BASED%29/Project_Pictures/) | PCB and project images |

## Transformerless SMPS-based design

This compact design uses a capacitive, transformerless mains supply followed by a Zener regulator and bridge rectifier arrangement. It is **not isolated** and should only be handled by qualified designers in a properly enclosed, mains-safe application.

### Circuit overview

- **AC input:** approximately 240 V AC through J1
- **Bridge rectifier:** D1-D4, 1N4007
- **Current-limiting and filtering components:** R1, 470 k ohm; R3, 100 ohm; C1, 470 nF; C2, 1000 uF
- **Zener regulation:** D5, 1N4733A
- **Current-limiting resistor:** R4, 1 k ohm
- **Status indication:** D6 LED with R2, 100 ohm
- **DC output:** 5 V through J2

### Transformerless files

| File | Description |
| --- | --- |
| [`TRANSFORMERLESS_SMPS_BASED/220 VOLT AC TO 5 VOLT DC/220 VOLT AC TO 5 VOLT DC.kicad_sch`](TRANSFORMERLESS_SMPS_BASED/220%20VOLT%20AC%20TO%205%20VOLT%20DC/220%20VOLT%20AC%20TO%205%20VOLT%20DC.kicad_sch) | KiCad schematic |
| [`TRANSFORMERLESS_SMPS_BASED/220 VOLT AC TO 5 VOLT DC/220 VOLT AC TO 5 VOLT DC.kicad_pcb`](TRANSFORMERLESS_SMPS_BASED/220%20VOLT%20AC%20TO%205%20VOLT%20DC/220%20VOLT%20AC%20TO%205%20VOLT%20DC.kicad_pcb) | KiCad PCB layout |
| [`TRANSFORMERLESS_SMPS_BASED/Schemtic.pdf`](TRANSFORMERLESS_SMPS_BASED/Schemtic.pdf) | Schematic PDF |
| [`TRANSFORMERLESS_SMPS_BASED/PROJECT PHOTOS/`](TRANSFORMERLESS_SMPS_BASED/PROJECT%20PHOTOS/) | Project images |

## Opening in KiCad

The schematic and PCB files are designed for **KiCad 10** or a compatible KiCad version.

1. Install KiCad.
2. Open the desired `.kicad_pro` project file.
3. Review and adjust the schematic and PCB before manufacturing.
4. Use **Plot** or **Fabrication outputs** from KiCad to generate Gerber and drill files.

## Manufacture and testing

Before manufacturing or assembly:

- Verify component values, footprints, transformer ratings, and regulator orientation.
- Check that the PCB has suitable creepage and clearance for the selected mains voltage.
- Confirm fuse, wire, terminal, enclosure, and insulation ratings.
- Use the manufacturer’s rated creepage and clearance requirements for the intended environment and pollution degree.
- Check both sides of the PCB for solder bridges and incorrect component placement.
- Test low-voltage and transformer-isolated sections before applying mains power.
- Measure output voltage with a properly rated isolated setup.
- Verify the circuit under no-load and rated-load conditions.
- Include a qualified electrical or electronics engineer in the review of any mains-voltage design.

The component values and traces shown here are a project reference, not a guarantee that the boards are safe or compliant with local electrical standards.

## Project structure

```text
.
├── (TRANSFORMER BASED)/
│   ├── Project_Pictures/
│   ├── 240 VOLT AC TO 5 VOLT DC SCHEMATIC.pdf
│   ├── VOLATGE REGULATOR.kicad_pcb
│   ├── VOLATGE REGULATOR.kicad_pro
│   └── VOLATGE REGULATOR.kicad_sch
├── TRANSFORMERLESS_SMPS_BASED/
│   ├── PROJECT PHOTOS/
│   ├── Schemtic.pdf
│   └── 220 VOLT AC TO 5 VOLT DC/
│       ├── 220 VOLT AC TO 5 VOLT DC.kicad_pcb
│       ├── 220 VOLT AC TO 5 VOLT DC.kicad_pro
│       └── 220 VOLT AC TO 5 VOLT DC.kicad_sch
└── README.md
```

## Author

Tushar Chand Gupta
