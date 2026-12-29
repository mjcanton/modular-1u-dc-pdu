# Parts List
The parts listed below are selected for `V1`. Quantities are for one complete unit with two supplies and two boards.

## Purchased Parts
| # | Description | Mfr | Mfr # | Qty | Notes |
|---|---|---|---|---|---|
| 1 | IEC 320-C14 Inlet | Adam Tech | IEC-GS-1-100 | 1 | Does not come with fuse |
| 2 | Fuse 5A, 5x20mm Ceramic Slow Blow | Littelfuse Inc. | 0215005.MXP | 1 |  |
| 3 | Fuse 5A, Mini Blade (ATM) | Littelfuse Inc. | 0297005.WXNV | 6 | Up to 3 per board |
| 4 | Fuse 3A, Mini Blade (ATM) | Littelfuse Inc. | 0297003.WXNV | 6 | Up to 3 per board |
| 5 | Power Supply, Slot 1 | Mean Well | LRS-35 or -50 | 1 | 5 V or 12 V DC variant, e.g. LRS-50-5 |
| 6 | Power Supply, Slot 2 | Mean Well | LRS-35, -50, -75, or -100 | 1 | 5 V or 12 V DC variant, e.g. LRS-100-12 |
| 7 | M3x0.5x6 Button Head Cap Screw | Bolt Depot | 7218 | 18 |  |
| 8 | M3x0.5x8 Button Head Cap Screw | Bolt Depot | 7219 | 4 | For power supplies; **do not use longer screws** |
| 9 | M3x0.5x6 Flat Head Cap Screw | Bolt Depot | 7212 | 12 |  |
| 10 | M3x0.5 5.59 OD Threaded Heatset Insert  | iNiTEQ | 810673030316 | 12 | Other sizes may require holes to be adjusted |
| 11 | Conn Spade Terminal, 14-16AWG #6 | Molex | 0190990027 | 10 | Power Supply terminals | 
| 12 | Conn QC Female, 14-16AWG 0.187x0.032 | Molex | 0190030056 | 8 | Inlet terminals |
| 13 | Lever Nut, 3-Conductor 24-10AWG | Wago | 221-413 | 3 | splice connector for mains wiring |
| 14 | Wire, 16AWG stranded | - | - |*| Rated for mains voltage; follow your local wiring color code |
| 15 | Power cord, IEC C13 | - | - | 1 | To suit your outlet |

## Manufactured Parts
| # | Description | Recommended Mfr | Qty | Notes |
|---|---|---|---|---|
| 16 | Power Distribution PCB | JLCPCB | 2 | See [ordering instructions](../board/README.md); Does not come with fuses |
| 17 | Rack Ears | SendCutSend | 2 | 16ga (0.060in) mild steel |
| 18 | Enclosure base | 3D printed | 1 | `enclosure_base.stl` |
| 19 | Enclosure lid | 3D printed | 1 | `enclosure_lid.stl` |
| 20 | Inlet cover | 3D printed | 1 | `mains_inlet_receiver.stl` |
| 21 | Faceplate | 3D printed | 1 | Choose  `face_plate_xx.stl` file that matches your supply voltages |
| 22 | Power supply terminal covers | 3D printed | 2 | Choose  `terminal_cover_lrs-xx.stl` files that match your supplies |
| 23 | Wago nut retainer | 3D printed | 1 | `wago-nut-retainer.stl` |

## PCB Parts Reference
Quantities are for **one board**. C1 and D5 are left empty on purpose.

| Reference | Description | Mfr | Mfr # | JLCPCB # | Qty |
|---|---|---|---|---|---|
| D1-D3 | LED, green | Kingbright | WP934CB/GD | C7425376 | 3 |
| D4 | LED, yellow | Kingbright | WP934CB/YD | C17238544 | 1 |
| F1-F3 | Mini blade fuse holder | Keystone | 3568 | C5249699 | 3 |
| J1 | Lever connector, 2-pole | WAGO | 2601-1102 | C7509568 | 1 |
| J2-J4 | Barrel jack, 5.5 x 2.1 mm | Same Sky (CUI) | PJ-102AH | C3096093 | 3 |
| R1-R4 | Resistor, 1 kΩ 1% 1/4 W, 1206 | UNI-ROYAL | 1206W4F1001T5E or equivalent | C4410 | 4 |
| SW1-SW3 | Toggle switch, SPDT | Dailywell | 1MS1T2B4M7QES | C496157 | 3 |