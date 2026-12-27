# Build Guide

## Materials and Tools
Only basic tools are required for this build. This guide assumes you are purchasing the PDU pcb assembled - it does not cover how to solder your own PCB.
- See [Parts List](docs/parts-list.md) for a full bill of materials
- Wire stripper / cutter / crimper tool for assembling spade connectors to wires
- Soldering iron for heatset inserts
- Multi-meter for checking continuity and setting supply voltage
- Assorted allen keys
- Assorted screwdrivers for power supply terminals and voltage adjustment
- Optional: 5.5 x 2.1 mm male barrel plug with bare leads for measuring output voltage of PDU jacks

## Preparing the 3D printed parts.
The printed parts which make up the enclosure should be printed with PETG, ABS, ASA, or any other high-temperature filament to prevent thermal deformation. UL-rated Flame Retardant filaments are encouraged. Print each of the parts listed in the table below.

| # | Description | Qty | File Name |
|---|---|---|---|
| 1 | Enclosure base | 1 | `enclosure_base.stl` |
| 2 | Enclosure lid | 1| `enclosure_lid.stl` |
| 3 | Inlet cover | 1 | `mains_inlet_receiver.stl` |
| 4 | Faceplate | 1 |  `face_plate-x-x.stl` match your supply voltage |
| 5 | Power supply terminal cover 1 | 1 | ** FILE TBD ** |
| 6 | Power supply terminal cover 2 | 1 | ** FILE TBD ** |

<img src="images/cad_renders/printed-parts.png" width="600">

### Printing the Front Panel
There are several different variants of the front panel available, depending on which power supply voltages you select for your build. You can also elect to design your own front panel. For best results, print the raised lettering on the last layer with a color that contrasts with the base material.

### Install Heat Set Inserts
The main enclosure uses threaded heat set inserts for two reasons:

1) The threads are re-usable; the lid can be removed many times without stripping threads
2) Heatset inserts provide superior pull-out strength. If you're mounting the PDU with the optional rack ears, you need to install the inserts on the side walls of the enclosure base. If you're not, you can skip them.

Installing the inserts requires a soldering iron. For best results, use a soldering tip designed for M3 heat set inserts. Start with a temperature lower than you think you need, and work slow, pushing lightly until the insert is seated flush. 

### Install the C14 Mains Inlet Receiver
The C14 inlet sits within a receiver which is mounted to the enclosure base. The inlet slides in the rear of the enclosure, and it is secured with two M3 screws. Pay special attention to the orientation of the inlet. Do not over-tighten the M3 screws.

## Prepare the C14 Mains Inlet

### Install the 5A Cartridge Fuse

The C14 inlet has a fuse drawer on the exterior face. Pull the drawer out and gently press the cartridge fuse into the drawer. The latch should firmly secure the fuse. Once the fuse is installed, close the drawer.

<img src="images/assembly_photos/c14-inlet-fuse-drawer.jpg" width="600">

### Wire Line and Neutral

It is recommended to  consult the manufacturer's documentation and verify continuity of the pins prior to wiring. The image below shows which terminals get connected. The colors in the schematic are for illustrative purposes only - always follow your local wiring color codes.

<img src="schematics/c14-inlet-wiring-schematic.png" alt="C14 mains inlet schematic" width="600">

Make two short jumpers with a female quick connector on each end. Measure and cut wires to length, and assemble female quick connectors to each wire. Tug each crimp to check it has made a good connection. Assemble the `L` and `N` wire from the plug & fuse terminals to the switch terminals

<img src="images/assembly_photos/c14-inlet-wired-2.jpg" alt="C14 mains inlet wired" width="600">

## Install the Power Supplies
Slot 1 (left, seen from the front) fits an LRS-35 or LRS-50. Slot 2 fits an LRS-35, -50, -75 or -100. Face the terminals toward the rear.

<img src="images/cad_renders/assembly_internal_2.png" width="600">

Fasten each supply from below with two M3x8 button head screws, using the pair of holes that lines up. **Do not use longer screws**, they can reach the electronics inside.

## Install the PDU Boards
Fasten each board with four M3x6 button head screws. Do not overtighten. Fit a mini blade fuse for each output, 5 A max. On a 5 V supply rated 10 A or more (LRS-50, -75, -100), use 3 A fuses on all three outputs to stay under the board's 10 A limit.

## Install the C14 Mains Inlet
Feed the line, neutral, and ground wires through the receiver, then press the inlet in from the rear until the clips lock. Check that no quick connector came loose.

## Wire Mains Power to the Power Supplies
> [!WARNING]
> The power cord should be **unplugged** will wiring mains power.

Use one 3-conductor Wago lever nut each for the line, neutral, and ground circuits. Each joins one wire from the mains inlet to one wire for each power supply. For example, line from the inlet, to the lever nut, and then one wire to `L` on each power supply.

1. Strip the lever nut ends about 10-11 mm. Crimp a spade terminal on each supply end.
2. Connect each supply: Line to `L`, neutral to `N`, and ground to the ground symbol. **Each power supply must be grounded.**
3. Tug each wire to check they are firmly seated. No bare copper should be visible.

## Wire DC Power to the PDU Boards
1. Cut a `+` and a `-` wire for each board, long enough to reach its supply. Strip the board end about 8-9 mm.
2. Lift the levers on the PDU inlet, insert the wires and close the levers. Seen from the front, - is the outer (right) terminal and + is the inner one. Verify with the markings on the board. Tug each wire to check it is secure.

Crimp a spade terminal on each wire and connect + to `+V` and - to `-V`. **The board has no reverse-polarity protection**, so trace each wire end to end. Keep the DC wires away from the mains wires.

## Install the Face Plate
Guide the switches, LEDs and jacks through the openings on the faceplate, then fasten with six M3x6 flat head screws. Do not over-tighten. Check that the voltage printed on each side matches the supply behind it.

## Check the Mains Wiring
These checks confirm that line, neutral, and ground reach both power supplies, and that none of them are shorted together. Remember, the power cord should still be **unplugged. Do not plug in the unit until every check passes.**

1. Set the multimeter to continuity and touch the probes together to confirm it beeps.
2. Work through the tables below. The inlet pins are inside the socket where the cord plugs in. The middle pin is ground; line and neutral are marked on the back of the inlet.

Verify each wire from the inlet reaches both supplies. Repeat each row for **both supplies**.

| Inlet pin | Other probe | Inlet switch | Expect (Pass) |
|---|---|---|---|
| Line | `L` terminal on the power supply | On | Beep |
| Line | `L` terminal on the power supply | Off | No beep |
| Neutral | `N` terminal on powerthe supply | On | Beep |
| Neutral | `N` terminal on powerthe supply | Off | No beep |
| Ground | Bare metal on the power supply case | On | Beep |
| Ground | Bare metal on the power supply case | Off | Beep |

Verify no mains wire is shorted. Both probes go on the inlet pins, with the inlet switch in the on position.

| Probe 1 | Probe 2 | Expect (Pass) |
|---|---|---|
| Line  | Neutral | No beep |
| Line  | Ground | No beep |
| Neutral | Ground | No beep |

### Install the Terminal Covers
Fit a cover over the terminals of both supplies. They are required to mitigate the risk of unintended contact with mains power; the lid vents sit above the mains terminals.

## Install the Lid
Fasten with six M3x6 flat head screws. If you are rack mounting, attach each ear with three M3x6 button head screws.

## First Start
> [!WARNING]
> These steps apply mains voltage. **Mains voltage can kill.** Keep the lid on, and unplug the cord before opening it.

### Verify the Supply Voltage
1. With nothing plugged into the outputs, plug in the cord and switch on. Both yellow IN lights should come on. If not, switch off and unplug.
2. Switch on one output at a time and measure at its jack. The center is positive. Expect 4.9-5.1 V or 11.9-12.1 V.

**TBD: adjusting a supply that is out of range**

### Test the Outputs and Indicator LEDs
1. Each green light should follow its switch. A dark light with the switch on means a blown fuse or no input.
2. **The 5 V and 12 V jacks are identical.** Check the label before plugging in a device; the wrong voltage can destroy it.
3. Connect one device at a time.
