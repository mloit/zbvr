# Battery Module Assembly Guide

![alt text][begin]

You've built your Vintage Radio. Now you want to take it on the go with you. This battery pack will let you unchain the radio from a power supply.

This guide is intended for beginners, but is not a tutorial on how to solder. There are plenty of good resources out there already for that. Instead this guide will just walk through the process of populating the board. Intermediate and advanced readers will likely want to just go from the [schematics][1]. 

This pack is intended to be used with the [Full PCB](/docs/Full%20PCB%20Assembly%20Guide) or an [Upgraded PCB](/docs/PCB%20Upgrade%20Guide). It will not work with a "standard" PCB configuration.

[1]: /assets/zbvr-bat-v1-a-sch.pdf
[begin]: /docs/assets/bat-blanks.png "Battery Module PCB Rendering"

---

## Materials
### PCB Only Bill Of Materials (BOM)
All items below can be purchased via this [list at DigiKey][2] The list includes additional items not listed here, but are used later in the radio assembly.

#### Soldered Components

- 1x 2 cell 18650 battery holder (`BK-18650-PC4`)
- 1x JST VH series 3 pin connector (`B3P-VH`)
- 1x Battery Charger Module 
    - [Amazon](https://www.amazon.com/Bloepum-Charging-Management-Lithium-Battery/dp/B0FB8K6PVR)
- 1x Battery Protection Module
    - [Amazon](https://www.amazon.com/dp/B0DDY32WF4?ref=ppx_yo2ov_dt_b_fed_asin_title)

#### Other Components

- 2x JST VH series 3 pin connector shell (`VHR-3N`)
- 3x JST VH Series 4in wire lead (`ASVHSVH16K102`)
- 4x M3x6 BHCS (Button Head Cap Screws) - attaching PCB to radio PCB mount
	- [Maker World M3x6 BHCS](https://ca.store.bambulab.com/products/m3-button-head-cap-machine-screws-bhcs) AA057
- 4x M3 Threaded heat-set insert nuts - attaching PCB to radio PCB mount (if not already installed on PCB mount)
	- [Maker World M3x5x4](https://ca.store.bambulab.com/products/round-threaded-brass-heat-insert-nut) AB012
	- [CNC Kitchen M3x5x4](https://cnckitchen.store/products/made-for-voron-gewindeeinsatz-threaded-insert-m3x5x4-100-stk-pcs)

**Note:** The two 18650 rechargeable lithium cells are not included in the BOM. These are standard cells and readily available from multiple sources.

### Required Materials

- Solder	

### Optional Materials

- solder wick / Desoldering braid

## Tools
### Required Tools

- Soldering Iron
- Wire Cutters

### Optional Tools

- Solder Sucker
- Tweezers
- Digital Volt Meter

[2]: https://www.digikey.com/en/mylists/list/4W6Q9O6ATI
[chg]: https://www.amazon.com/Bloepum-Charging-Management-Lithium-Battery/dp/B0FB8K6PVR
[prot]: https://www.amazon.com/dp/B0DDY32WF4?ref=ppx_yo2ov_dt_b_fed_asin_title

---

## Assembly

### Module Preparation
Before we can solder the modiles to the PCB, we need to do some minor preparation work to tehm first.

#### Charger Module
The charger module needs to be configured for 2 cell series mode to operate correctly. This is simply done by shorting out he `SET` jumper on the board with a little solder.

1. Locate the `SET` jumper identified in the photo <br>![alt text][chg1]
2. Add a solder bridge across the two pads <br>![alt text][chg2]

**NOTE:** In the photos above, the poer input is on the right hand side that has the 5 holes. The output is on the left with only the 2 holes. Keep this orientation in mind for when you go to install it on the PCB later.

[chg1]: ./assets/chg-pre.png "Photo showing location of the set jumber on the charger board"
[chg2]: ./assets/chg-done.png "Photo showing the shorted jumper"

#### Battery Protection Board
The battery protection board comes with 3 nickel weld pads soldered onto the board for tab welding. We want to remove these and clear out the pad hole below. Just touch your soldering iron to the nickel pad, add a little solder to improve thermal transfer, and you should be able to jsut slide the pad off of th epcb with the iron.

1. Locate the 3 nickel pads identified in the photo <br>![alt text][bms1]
2. Remove the pads by heating them with a soldering iron, and then remove any solder from the holes below <br>![alt text][bms2]

[bms1]: ./assets/bms-pre.png "Photo showing locations of the 5 nickel pads on the battery protection board"
[bms2]: ./assets/bms-done.png "Photo showing the battery protection board with the nickel pads removed"

---

### PCB Soldering

The general process for soldering the PCB will consist of moving from the surface mounted modules on the bottom of the PCB, to the connector and battery holder on the top.

- Modules
- Through-hole connectors

##### Blank PCB - Top

![Blank PCB Rendering - Top](./assembly-renderings/zbvr-bat-v1-top.png)

##### Blank PCB - Bottom

![Blank PCB Rendering - Bottom](./assembly-renderings/zbvr-bat-v1-bot.png)

---

#### Modules
For soldering the modules, we will be doing a bit of a hack to effectively surface mount them. These modules are not really designed to be PCB mounted directly. As such, I recommend adding a little solder (very little) to the pads on the bottom side of our PCB, as well as the inderside of the modules themselves. We don't want so much that it will raise the module, just enough to wet the pad when we reflow it with the iron. Also be sure not to create a bulge on the top sode of our custom PCB, as that may interfere with the battery holder.

As a general process, when soldering the modules, apply a little solder to the mating surface pads ob the two boards. Align the module onto the PCB using the pad holes aas reference. Insert the tip of your soldering iron into the hole of the module to reflow the solder. You can add a little more at the tip at this point to improve thermal conductivity. Once it has reflowed, remove the iron, and repeat the proccess for the other pads.

##### Battery Protection Module

The battery module only has one orientation that it will fit, so just line up the pads as best you can.
1. Battery Protection Module <br>![alt text][step1]

##### Charger Module

The charger module has a symmetric pad layout, and it is important that we get the orientation correct. Both the LED and the `SET` jumper we configured earlier should be on the same side as the QR Code on the PCB silkscreen.

1. Battery Protection Module <br>![alt text][step2]

At this point the bottom of the PCB should look like this

![alt text][bot-done]

---

#### Connectors

##### Main Board Connector

1. JST-VH3: J1 <br>![alt text][step3]

The installed connector should look like this

![alt text][Con-VH]

##### Battery Holder

The battery holder is symmetric with its pins. Align the side of the hoder with the two embossed `+` (plus) marks, with the two plis marks on the PCB. This is not critical as the contacts are symmetrical, but helps keep the marks correct so you install the cells in the correct orientation.
1. BK-18650-PC4: B1 <br>![alt text][step4]

At this point the top of the PCB should look like this.

![alt text][top-done]

[step1]: ./assembly-renderings/zbvr-bat-v1-m1-bms.png ""
[step2]: ./assembly-renderings/zbvr-bat-v1-m2-chg.png ""
[bot-done]: ./assembly-renderings/zbvr-bat-v1-bot-fin.png ""
[step3]: ./assembly-renderings/zbvr-bat-v1-con-vh3.png ""
[step4]: ./assembly-renderings//zbvr-bat-v1-con-pc4.png ""
[top-done]: ./assembly-renderings/zbvr-bat-v1-top-fin.png ""
[Con-VH]: /docs/assets/detail/zbvr-bat-v1-vh-orient.png ""

---

### Wiring Assembly
Next is to make our interconnect cable to bring power to and from the battery module to the main PCB.

**IMPORTANT:** Pay attention to the shell orientations so that Pin 1 of one side goes to pin 1 of the other.

1. Insert the pre-crimped leads into the connector shells. Connection should go from pin 1-1, 2-2, 3-3. Note how in the photos below this results in the shells being flipped relative to each other when the wires don't cross or twist <br>![alt text][wire1]![alt text][wire2]


[wire1]: ./assets/bat-cable-top.png "Photo showing the assembled cable from the top"
[wire2]: ./assets/bat-cable-side.png "Photo showing the assembled cable from the side"

---

## Installation
Now for the final steps. Putting it all together

1. Install the four heat inserts where shown, if not already installed <br>![alt text][assy1]
2. Attach battery PCB using 4 M3x6 screws throgh the 4 holes in the bottom of the battery holder<br>![alt text][assy2]
3. Connect the cable between the main PCB and the battery PCB <br>![alt text][assy3]
4. Install the assembly in your radio and install the batteries note the orientation with the positive of the batteries towards the connector<br>![alt text][assy4]


[assy1]: ./assets/mount-back.png "Photo showing where the heat inserts should be installed on the PCB radio mount"
[assy2]: ./assets/mount-bat.png "Photo showing mounted battery module onto the Radio PCB mount"
[assy3]: ./assets/bat-wired.png "Photo showing the board to board cable installed"
[assy4]: ./assets/bat-installed.png "Photo showing the whole assembly installed with batteries"

---
## Fin
Congratulations! You now have a battery powered vintage radio to take on the road with you wherever you want to go. Enjoy!

![alt text][fin-top]
![alt text][fin-bot]

[fin-top]: /docs/assets/zbvr-bat-v1-renders/zbvr-bat-v1-iso-top.png "Battery Module PCB Rendering"
[fin-bot]: /docs/assets/zbvr-bat-v1-renders/zbvr-bat-v1-iso-bot.png "Battery Module PCB Rendering"
