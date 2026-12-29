# Modular 1U DC PDU

> [!WARNING]
> **Work in progress.** This project is new, and V1 has not been built or tested yet. Build at your own risk.

<img src="docs/images/cad_renders/assembly-front.png" width="800">

A DC power distribution unit for 10-inch racks or the desktop. Each board takes DC from one enclosed power supply and feeds three fused, switched, barrel-jack outputs. The enclosure holds two supplies and two boards, so one unit can deliver two voltages.

## How It Works
Mains power enters through a fused, switched inlet and feeds two power supplies. Each supply converts it to 5 or 12 V DC for its own PDU board, and each board splits that into three outputs with their own fuse and switch.

The two sides are independent after the inlet, so they can run at different voltages.

<img src="docs/schematics/schematic-overview-simplified.svg" width="800">

This is a simplified view: each line stands for a complete circuit, and ground is not shown. See the [Build Guide](docs/build-guide.md) for the full wiring schematics.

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

<img src="docs/images/cad_renders/assembly-iso.png" width="800">

### Power Supply Support
The enclosure is designed around Mean Well's LRS series of power supplies. Compatibility is listed below.

| Supply 1 (Left) | Supply 2 (Right) |
|---|---|
| Mean Well LRS-35 or LRS-50 (Pictured) | Mean Well LRS-35, LRS-50, LRS-75, or LRS-100 (Pictured)|

<img src="docs/images/cad_renders/assembly-internal-top-LRS50-LRS100-2.png" width="800">

## Build It
The [Parts List](docs/parts-list.md) and [Build Guide](docs/build-guide.md) can be found under `docs/`.

## Disclaimer
**This project contains mains wiring, and mains voltage can kill.** If you build, modify, or use this project, you do so entirely at your own risk. The author provides these files without any warranty or guarantee of safety, reliability, or fitness for any particular purpose, and accepts no liability for any damage, injury, loss, or other consequences resulting from their use.

## License
[CERN Open Hardware Licence v2 - Strongly Reciprocal (CERN-OHL-S)](LICENSE)
