# Build Guide

## Before You Start

### Wiring Precautions

> [!WARNING]
> This project contains mains wiring. **Mains voltage can kill.** Following this guide does not guarantee your safety. Make sure you are qualified and comfortable to complete the work safely, or consult with a certified professional.

It is recommended to consult the manufacturer's documentation and installation instructions for all components. Verify pinouts match this guide prior to wiring. 

Always follow your local wiring color codes.

### Required Materials and Tools
Only basic tools are required for this build. This guide assumes you are purchasing the PDU pcb assembled - it does not cover how to solder your own PCB.
- See [Parts List](parts-list.md) for a full bill of materials
- Wire stripper / cutter / crimper tool for assembling spade connectors to wires
- Soldering iron for heatset inserts
- Multi-meter for checking continuity and setting supply voltage
- Assorted allen keys
- Assorted screwdrivers for power supply terminals and voltage adjustment
- Optional: 5.5 x 2.1 mm male barrel plug with bare leads for measuring output voltage of PDU jacks

## Preparing the 3D Printed Parts
The printed parts which make up the enclosure should be printed with PETG, ABS, ASA, or any other high-temperature filament to prevent thermal deformation. UL-rated Flame Retardant filaments are encouraged. Print each of the parts listed in the table below.

| # | Description | Qty | File Name |
|---|---|---|---|
| 1 | Enclosure base | 1 | `enclosure_base.stl` |
| 2 | Enclosure lid | 1| `enclosure_lid.stl` |
| 3 | Inlet cover | 1 | `mains_inlet_receiver.stl` |
| 4 | Faceplate | 1 |  `face_plate_x-x.stl` match your supply voltage |
| 5 | Power supply terminal cover 1 | 1 | `terminal_cover_lrs-35-50.stl` |
| 6 | Power supply terminal cover 2 | 1 | `terminal_cover_lrs-35-50.stl`, `terminal_cover_lrs-75.stl`, or `terminal_cover_lrs-100.stl` |
| 7 | Wago Nut Retainer | 1 | `wago-nut-retainer.stl` |

<img src="images/cad_renders/printed-parts.png" width="800">

### Printing the Front Panel
There are several different variants of the front panel available, depending on which power supply voltages you select for your build. You may also elect to design your own front panel. For best results, print the raised lettering on the last layer with a color that contrasts with the base material.

<img src="images/cad_renders/face-plates.png" width="800">

#### Slicer Tips for Front Panel
Getting the front panel text to print cleanly can be challenging. The following slicer settings may improve your results. I use SuperSlicer, but the same principles apply to other slicers.
- Use variable-width perimeters to eliminate gap fill (e.g. Arachne `minimum perimeter width` to 70% in SuperSlicer)
- Only one perimeter on top surfaces, minimum width 0
- If you don't have a printer which natively does color changing, program a color change via a pause on the last layer (M600 or similar)
- Use a skirt with the same maximum height as the faceplate to prevent leak/ooze at color swap
- Slow down top layer print speed, 15-20 mm/s

### Install Heat Set Inserts
The main enclosure uses threaded heat set inserts for two reasons:

1) The threads are re-usable; the lid can be removed many times without stripping threads
2) Heatset inserts provide superior pull-out strength. If you're mounting the PDU with the optional rack ears, you need to install the inserts on the side walls of the enclosure base. If you're not, you can skip them.

Installing the inserts requires a soldering iron. For best results, use a soldering tip designed for M3 heat set inserts. Start with a temperature lower than you think you need, and work slow, pushing lightly until the insert is seated flush. 
- (6) inserts are required for the enclosure lid.
- (6) inserts are required to install the optional rack ears, (3) per side.

<img src="images/assembly_photos/heat-set-inserts.jpg" width="800">

### Install the C14 Mains Inlet Receiver
The C14 inlet sits within a receiver which is mounted to the enclosure base. The receiver slides into the rear of the enclosure, and it is secured with (2) M3x6 screws through the base of the receiver. **Do not use longer screws** or they will penetrate the bottom of the enclosure.

Pay special attention to the orientation of the receiver. Do not over-tighten the M3 screws. Do not install the C14 inlet yet, **only install the 3D printed receiver.**

<img src="images/assembly_photos/inlet-receiver-installed.jpg" width="800">

> [!Note]
> The inlet receiver fits fairly snug within the rear cutout. If it does not fit, do not force it. You may need to lightly sand the receiver depending on your printer's tolerances.

## Prepare and Install the C14 Mains Inlet

### Install the 5A Cartridge Fuse

The C14 inlet has a fuse drawer on the exterior face. Pull the drawer out and gently press the cartridge fuse into the drawer. The latch should firmly secure the fuse. Once the fuse is installed, close the drawer.

<img src="images/assembly_photos/c14-inlet-fuse-drawer.jpg" width="800">

### Wire Line and Neutral Jumpers

The image below shows which terminals get connected. The colors in the schematic are for illustrative purposes only; follow your local wiring color codes for all wiring.

<img src="schematics/c14-inlet-wiring-schematic.png" width="800">

Make two short jumpers with a female quick connector on each end. Measure and cut wires to length, and assemble female quick connectors to each wire. Tug each crimp to check it has made a good connection. Assemble the `L` and `N` wire from the plug & fuse terminals to the switch terminals.

<img src="images/assembly_photos/c14-inlet-wired-2.jpg" alt="C14 mains inlet wired" width="800">

### Wire Inlet Pigtails
Next, make three pigtails about 250mm (10in) long with female quick connectors on **one end only**. The other end will be stripped and installed to the Wago lever nut splice connector at a later step. Install the ground, line, and neutral pigtails to the C14 inlet.

<img src="images/assembly_photos/c14-inlet-pigtails.jpg" width="400"> <img src="images/assembly_photos/c14-inlet-wired-3.jpg" width="400">

### Install the C14 Mains Inlet
Feed the loose line, neutral, and ground wires through the inlet receiver, then press the inlet in from the rear until the clips lock. Check that the quick connectors are still secure to the inlet terminals.

<img src="images/assembly_photos/c14-inlet-installed-back.jpg" width="400"> <img src="images/assembly_photos/c14-inlet-installed.jpg" width="400">

## Install the Power Supplies
Slot 1 (left, seen from the front) fits an LRS-35 or LRS-50. Slot 2 fits an LRS-35, -50, -75 or -100. Face the terminals toward the rear.

<img src="images/cad_renders/assembly-internal-top-LRS50-LRS100-2.png" width="800">

Fasten each supply from below with two M3x8 button head screws, using the pair of holes that lines up with your power supply. **Do not use longer screws**, they can reach the electronics inside.

## Install the PDU Boards
Fasten each board with four M3x6 button head screws. Do not overtighten. Install a mini blade fuse for each output, **5 A max** per output. If you are using a supply rated 10 A or more (e.g. LRS-50-5, LRS-75-5, or LRS-100-5), use 3 A fuses on all three PDU outputs to stay under the PDU board's 10 A input limit.

> [!NOTE]
> To Do: Add pictures of installed PDU with fuse installed

## Wire Mains Power to the Power Supplies
> [!WARNING]
> The power cord should be **unplugged** while wiring mains power.

Use one 3-conductor Wago lever nut each for the line, neutral, and ground circuits. Each joins one wire from the mains inlet to one wire for each power supply. Be mindful of where the Wago lever nuts will rest once all wiring is complete when measuring and trimming wires to length.

1. Trim excess wiring from C14 inlet if needed, and then strip the lever nut ends about 11 mm.
2. Connect the C14 inlet wires to each lever nut
3. Measure and cut wires to go from the lever nut to each power supply. Strip the lever nut ends about 11 mm and install.
4. Crimp spade terminals to each wire which goes to the power supplies.
5. Connect each supply: Line to `L`, neutral to `N`, and ground to the `ground symbol`. **Each power supply must be grounded.**
6. Tug each wire to check they are firmly seated. No bare copper should be visible.

The schematic below illustrates the completed mains electrical circuit. Verify all connections visually before moving to the next step.

<img src="schematics/schematic-mains.svg" width="800">

7. Stack the three lever nuts flat near the inlet receiver and back wall, with the wires facing the front of the enclosure. Check that every lever is fully closed.
8. Press the Wago nut retainer over the stack and fasten it with two M3x6 button head screws. **Do not use longer screws** or they will penetrate the bottom of the enclosure. Check that no wire is pinched.

## Wire DC Power to the PDU Boards
Each PDU board normally gets its own dedicated power supply; this guide outlines this process. Optionally, only one supply can be used to feed both boards if it has enough current for all of the connected devices. In that case, both boards run at the same voltage.

1. Measure and cut a `+` and a `-` wire for each board, long enough to reach its supply. 
2. Strip one end and crimp a spade fork terminal on each wire. Connect the `+` wire to `+V` terminal on the power supply and the `-` wire to `-V` terminal on the power supply. After securing, tug each wire to ensure they are securely fastened to the supply.
3. Next, measure, strip, and install the PDU end. Trim any excess length and strip the wire jacket about 8-9 mm. Keep the DC wires away from the mains wires when possible.
4. Lift the levers on the PDU inlet, insert the wires and close the levers. Seen from the front, `-` is the outer (right) terminal and `+` is the inner (left) terminal. Verify with the markings on the board. Tug each wire to check it is secure.

**The board has no reverse-polarity protection.** The schematic below illustrates the DC electrical circuit for one supply. Verify all connections visually before moving to the next step. 

<img src="schematics/schematic-simplified-dc.svg" width="800">

## Wiring Verification
Visually inspect all wiring. Double check that all connections are secure and routed correctly. See the reference schematic below for a typical installation.

<img src="schematics/assembly-wiring-overlay.png" width="800">

### Check the Mains Wiring
These checks confirm that line, neutral, and ground reach both power supplies, and that none of them are shorted together. Remember, the power cord should still be **unplugged. Do not plug in the unit until every check passes.**

1. Set the multimeter to continuity and touch the probes together to confirm it beeps.
2. Work through the tables below. The inlet pins are inside the socket where the power cord plugs in. The middle pin is ground; line and neutral are marked on the back of the inlet as shown below.

<img src="schematics/c14-inlet-pins-schematic.png" width="800">

#### Supply Continuity Check
Verify each wire from the inlet reaches both supplies. Repeat each row for **both supplies**.

| Probe 1 (Inlet) | Probe 2 (Supply) | Inlet switch | Expect (Pass) |
|---|---|---|---|
| Line | `L` terminal on the power supply | On | Beep |
| Line | `L` terminal on the power supply | Off | No beep |
| Neutral | `N` terminal on the power supply | On | Beep |
| Neutral | `N` terminal on the power supply | Off | No beep |
| Ground | Bare metal on the power supply case | On | Beep |
| Ground | Bare metal on the power supply case | Off | Beep |

#### Short Circuit Check
Verify no mains wire is shorted. Both probes go on the inlet pins, with the inlet switch in the **on position**.

| Probe 1 | Probe 2 | Expect (Pass) |
|---|---|---|
| Line  | Neutral | No beep |
| Line  | Ground | No beep |
| Neutral | Ground | No beep |

### Install the Terminal Covers
Fit a cover over the terminals of each power supply. They are required to mitigate the risk of unintended contact with mains power; the lid vents sit above the mains terminals.

> [!NOTE] 
> To Do: Add images of installed terminal covers

## Install the Face Plate
Guide the switches, LEDs and jacks through the openings on the faceplate, then fasten with six M3x6 flat head screws. Do not over-tighten. Check that the voltage printed on each side matches the supply behind it.

### Install the Lid
Fasten with six M3x6 flat head screws. If you are rack mounting, attach each ear with three M3x6 button head screws.

## First Start
> [!WARNING]
> These steps apply mains voltage to the system for the first time. As a reminder, **Mains voltage can kill.** Always keep the lid on and unplug the cord before opening it.

### Verify the Supply Voltage
1. With nothing plugged into the PDU outputs, plug in the mains power cord, and flip the rear switch on. Both yellow `IN` lights on the front of the PDU faceplate should come on. 
 
> [!Note]
> If one stays dark, switch off mains power, unplug the mains power cord, open the enclosure, and check that board's `+` and `-` wires are wired correctly and securely fastened.

2. Switch on one output at a time and measure at its jack. The center is positive. Expect 4.9-5.1 V or 11.9-12.1 V.

> [!Note] 
> To Do: Add instructions for adjusting a power supply voltage

### Test the Outputs and Indicator LEDs
1. Each green light should follow its switch. A dark light with the switch on means a blown fuse or no input.
2. **The 5 V and 12 V jacks are identical.** Check the label before plugging in a device; the wrong voltage can destroy it.
3. Connect one device at a time.