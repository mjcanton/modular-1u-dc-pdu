# Modular 1U DC PDU

> [!WARNING]
> **Work in progress.** This project is new, and V1 has not been built or tested yet. Build at your own risk.

![Front view of the PDU assembly](docs/images/assembly_front_cropped.png)

A DC power distribution unit for 10-inch racks or the desktop. Each board takes DC from one enclosed power supply and feeds three fused, switched, lit barrel-jack outputs. The enclosure holds two supplies and two boards, so one unit can deliver two voltages.

## Specification
| Parameter | Description |
|---|---|
| Form Factor | 10in Rack - 1U, or benchtop |
| Dimensions (mm) | Main Enclosure: 212 Width x 43 Height x 202 Depth |
| AC Input | 120 or 240 V AC with fused IEC 320-C14 inlet |
| DC Supply | (2) slots, 5 or 12 V DC each. Slot 1: 35-50 W. Slot 2: 35-100 W|
| DC Outputs | (3) switched, fused outlets per supply, 5.5 x 2.1mm barrel jacks. 5A MAX per output, each PDU board can handle 10A MAX on input. |
| Indicators | One light per supply input (IN) and one per output (ON) |
| Enclosure | 3D printed; optional rack ears |

## PDU Board Versions
| Version | Voltage | Input | Outputs |
|---|---|---|---|
| V1 | 5-12 V DC | 10 A max per board | 3, 5.5 x 2.1 mm, center positive, mini blade fuse, 5 A max each |

For V1 boards, use the 5 V or 12 V power supplies only. **Do not run V1 at 24 V**: its LED resistors will overheat.

Some 5 V models (LRS-50, LRS-75, LRS-100) can supply more than the board's 10 A limit. Size the output fuses to keep the total under 10 A.

## Enclosure
The 3D printed enclosure can sit on a benchtop, on a 10-inch rack shelf, or mount directly in a 10-inch rack with the optional ears. It is confirmed to fit GeeekPi's shelf designed for their 10in racks.

The enclosure should be 3D printed with PETG, ABS, ASA, or any other high-temperature filament to prevent thermal deformation. UL-rated Flame Retardant filaments are encouraged.

![ISO view of the PDU assembly](docs/images/assembly_iso.png)

### Power Supply Support
The enclosure is designed around Mean Well's LRS series of power supplies. Compatibility is listed below.

| Supply 1 (Left) | Supply 2 (Right) |
|---|---|
| Mean Well LRS-35 or LRS-50 | Mean Well LRS-35, LRS-50, LRS-75, or LRS-100|

![Internal view of the PDU assembly](docs/images/assembly_internal_2.png)

## Warning
The enclosure contains mains wiring. Mains voltage can kill. Unplug the unit before opening it, ground both power supply cases, and fit the terminal covers before plugging it in.

## Before First Power-Up
- **Check polarity.** The board has no reverse-polarity protection. Swapped + and - wires at the input will reach your devices.
- **Set the voltage.** Measure each supply with a multimeter and adjust it before connecting anything.
- **Fit the fuses.** Each output takes a mini blade (ATM) fuse, 5 A max. Size it to the device.

## Disclaimer
If you build, modify, or use this project, you do so entirely at your own risk. The author provides these files without any warranty or guarantee of safety, reliability, or fitness for any particular purpose, and accepts no liability for any damage, injury, loss, or other consequences resulting from their use.

## License
Copyright (c) 2026 mjcanton. Licensed under the [CERN Open Hardware Licence Version 2 - Strongly Reciprocal](LICENSE) (CERN-OHL-S-2.0).

You can build, change and sell this design. If you share or sell a version of it, you must make its complete design files available under the same license.

Third-party files keep their own licenses. See [`board/README.md`](board/README.md).
