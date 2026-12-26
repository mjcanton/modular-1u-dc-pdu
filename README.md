# Modular 1U DC PDU

A DC power distribution unit for 10-inch racks or the desktop. Each board takes DC from one enclosed power supply and feeds three fused, switched, lit barrel-jack outputs. The enclosure holds two supplies and two boards, so one unit can deliver two voltages.

## Board versions
| Version | Voltage | Input | Outputs |
|---|---|---|---|
| V1 | 5-12 V DC | 10 A max per board | 3, 5.5 x 2.1 mm, center positive, mini blade fuse, 5 A max each |

**Do not run V1 at 24 V.** Its LED resistors would overheat.

## What's here
| Folder | Holds |
|---|---|
| `board/` | KiCad project, parts library, files sent to the board house |
| `cad/` | Enclosure, faceplates and rack ears: STEP, STL, DXF, drawings |
| `docs/` | Wiring, build guide, full parts list, images |

## Warning
The enclosure contains mains wiring. Mains voltage can kill. Unplug the unit before opening it, ground both power supply cases, and fit terminal covers.

## Credits
The switch footprint `SW_100SP1T2B4M7QE` comes from SnapMagic, CC BY-SA 4.0 with Design Exception 1.0.
