# BC-250 power interface PCB

Custom 60 × 40 mm, two-layer power interface between the ESP32-S3 monitor, an ATX power supply and the AMD BC-250. Revision: 2026-09-23. The schematic was reconstructed from the PCB netlist.

## Circuit overview

- Fused +5VSB standby input and supply decoupling.
- 40106 Schmitt-trigger stages for pulse conditioning and power-on reset.
- 74HC74 toggle latch and 2N7000 output for ATX PS_ON#.
- LTV817C optocouplers for the physical button and ESP32 power/button requests.
- BC-250 STATE feedback and a dedicated ESP32 interface connector.

| Connector | Role |
|---|---|
| J1 | ATX standby, ground and PS_ON# |
| J2 | Physical pushbutton |
| J3 | ESP32 standby supply, ground, button sense, power request, STATE and BC-250 button request |
| J4 | BC-250 power button, STATE and ground |

## Electrical schematic and component render

[![English electrical schematic — full vector view](images/schematic-en.svg)](images/schematic-en.svg)

[Detailed circuit notes and original schematic](SCHEMATIC.md)

![Illustrative isometric component render](images/render.svg)

The English schematic is a vector presentation of the supplied reconstructed PDF, organized into eight labelled functional blocks. Original schematic artwork is retained separately. The isometric illustration uses the actual KiCad footprint positions, with approximate component bodies. Neither image is a manufacturing file.

## Integration and limitations

See [firmware configuration, wiring and safety](../../docs/BC250_POWER.md). The latch has no independent readback. The design is not presented as electrically qualified: verify signal voltage, standby behavior, power sequencing and the complete board before connecting it to hardware. The physical button LED is external to this PCB. Do not use the component illustration for manufacturing.
