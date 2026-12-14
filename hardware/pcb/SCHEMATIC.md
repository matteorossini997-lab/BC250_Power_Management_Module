# Electrical schematic — English

The schematic is divided into eight functional sections. The English SVG uses circuit paths extracted from the supplied reconstructed KiCad PDF, with selectable labels, translated section headings and a larger layout. This is a presentation copy, not a new electrical design or a substitute for checking the original KiCad project.

[![BC-250 English electrical schematic](images/schematic-en.svg)](images/schematic-en.svg)

Click the diagram to zoom in at full vector resolution.

| Section | Components / interfaces |
| --- | --- |
| Standby supply and fuse | J1_ATX1, F1 (1 A FAST), C1 (220 uF 16 V), C2/C3 (100 nF) |
| Power-on reset | R3 (10 kΩ), D1 (1N4148), C5 (1 uF 63 V), U1B/U1C (40106) |
| ATX control, latch and PS_ON# output | R5 (330 Ω), U4 (LTV817C), R2 (220 Ω), R1 (100 kΩ), C4 (1 uF 63 V), U1A (40106), U2A (74HC74), R4 (10 kΩ), Q1 (2N7000) |
| ESP32 interface | J3, six-pin connection |
| BC-250 button control and status | R7 (330 Ω), U5 (LTV817C), R8 (100 kΩ), J4 |
| Physical pushbutton input | J2, R6 (680 Ω), U3 (LTV817C) |
| Unused logic gates | U1D, U1E, U1F, U2B |
| Integrated-circuit power supply | U1G (40106), U2C (74HC74) |

Matching labels denote identical electrical nets. X denotes an open pin. H1/H2 are mounting holes. The pushbutton LED is external to this PCB.

The original Italian raster preview is retained as [schematic.png](images/schematic.png). The English presentation does not establish hardware qualification.
