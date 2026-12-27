## Ordering the Assembled PCB
One PDU unit needs up to two assembled PDU boards. The files in `production/` are formatted for JLCPCB, with JLCPCB part numbers.

| File | Purpose |
|---|---|
| `production/pdu.zip` | Gerber and drill files |
| `production/bom.csv` | Parts list (BOM) |
| `production/positions.csv` | Part positions (CPL) |

### Ordering from JLCPCB
1. Upload `pdu.zip` and set / verify the board options:

   | Option | Value |
   |---|---|
   | Layers | 2 |
   | Dimensions | 98 x 32 mm |
   | Thickness | 1.6 mm |
   | Outer copper | 1 oz |
   | Surface finish | HASL |

2. Turn on **PCB Assembly** and set the assembly options:

   | Option | Value |
   |---|---|
   | PCBA type | Economic |
   | Assembly side | Top |
   | Tooling holes | Added by JLCPCB |

3. Upload `bom.csv` as the BOM and `positions.csv` as the CPL.
4. Check that all 7 BOM lines are matched and in stock.
5. **Check the placement preview.** Some parts can appear rotated wrong. On the V1 order, the switches needed a quarter turn clockwise and the jacks a half turn. Before you confirm your order, confirm that:
   - Switch levers, jack openings and LEDs point out over the front edge.
   - The input connector's wire openings face the rear.
   - Every pin sits on its hole.

   Check again if you change any order option, and when JLCPCB sends the placement for approval.

> [!Note]
> - C1 and D5 are left empty on purpose. 
> - Blade fuses are not included with the board and must be ordered separately; see the [Parts List](../docs/parts-list.md).

### Other Manufacturers
Any manufacturer that offers through-hole assembly, such as PCBWay, should be able to build this board.

1. Upload `pdu.zip` and use the same board options as above.
2. Make a BOM in the manufacturer's format, using the manufacturer part numbers in [Parts List - PCB Parts Reference](../docs/parts-list.md#pcb-parts-reference).
3. Send `positions.csv` as the centroid (pick and place) file. Reformat it if they ask.
4. Tell them to leave C1 and D5 empty, and ask for a placement drawing or photo to approve before assembly.

## Credits
- Switch footprint (`SW_100SP1T2B4M7QE`): SnapMagic, CC BY-SA 4.0.
