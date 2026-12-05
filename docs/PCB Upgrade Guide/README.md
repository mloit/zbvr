# PCB Upgrade Guide

![alt text][begin]

This guide is for upgrading a PCB built with the "standard" configration to one with the "full" configuration. Allowing for use of an external DC power supply and/or the internal [battery pack module](/docs/Battery%20Module%20Assembly%20Guide).

This guide is intended for beginners, but is not a tutorial on how to solder. There are plenty of good resources out there already for that. Instead this guide will just walk through the process of populating the board. Intermediate and advanced readers will likely want to just go from the [schematics][1]. 

[1]: /assets/zbvr-pwb-v1-a-sch.pdf
[begin]: /docs/assets/final-assy.jpg "populated standard radio PCB board"

---

## Usage

When the PCB has been built for an external power supply, and/or the internal [battery pack module](/docs/Battery%20Module%20Assembly%20Guide) it must be powered from one of those sourcces. Do not try to power the board from the USB on the `RP2040-Zero` module, or you may damage the voltage regulator. By the same token, the battery cannot be chared via the USB connection. Charging, and plugged-in operation are both done via the DC barrel connector. If you need to update the firmware on the `RP2040-Zero` you shoudl remove the module from the radio PCB before doing so. (There is one exception. If the board is configured to power off the `RP2040` as described in the [board preparation](#board-preparation) section. The firmware may be updated voa USB, without removing the module, if the radio is powered off)

Note that there are some sacrifices with each configuration:

- When the RP2040 is always powered, the negative side is that it consumes power even when off, thus can discharge the battery. On the positive side, session-to-session features of the firmware such as remebering what albums are present, and the last track played work as expected. 

- When the RP2040 is powered off, the positive side is that it consumes virtually no power even when off, thus preserving battery life. On the negative side, session-to-session features of the firmware such as remebering what albums are present, and the last track played will not work. Becaue the micro is starting cold with each power-on it will always start from the album 1 / track 1 position. 

---

## Materials
### PCB Only Bill Of Materials
All items below (except the RP2040-Zero) can be purchased via this [list at DigiKey][2] The list includes additional items not listed here, but are used later in the radio assembly.

#### Soldered Components

- 2x 100nF capacitor (`104` / 0.1uF - `C320C104K5R5TA`)
- 2x 47uF Capacitor (`25YXM47MEFR5X11`)
- 2x 3A Schottky Diode (`1N5820-E3/54`)
- 1x PTC 1.85A Self-Resetting Fuse (`30R185UU`)
- 1x DC-DC Converter 5V/8W (`OKI-78SR-5/1.5-W36-C`)
- 1x JST VH series 3 pin connector (`B3P-VH`)
- 1x DC Power JAck 2.1mm centre (`54-00166`)

**Note:** the BOM does NOT include the external DC supply, as it will depend on your region. The requrements are 10W or more power, 9-12V. 5.5mm barrel with 2.1mm pin, centre positive.

- Example for North America: [GlobTek WR9HD1333CCP-F(R6B)][dk-psu-us] (Digikey)

[dk-psu-us]: https://www.digikey.ca/en/products/detail/globtek-inc/WR9HD1333CCP-F-R6B/13245472

### Required Materials

- Solder	

### Optional Materials

- solder wick / Desoldering braid

## Tools
### Required Tools

- Soldering Iron
- Wire Cutters

### Optional Tools

- 3D printed lead bending jig [files & instructions](/docs/Soldering%20Aids/README.md#lead-bending-tool)
- 3D printed PCB holder [files & instructions](/docs/Soldering%20Aids/README.md#pcb-holder)
- Solder Sucker
- Tweezers
- Digital Volt Meter

[2]: https://www.digikey.com/en/mylists/list/QIRFQ48IGT

---

## Assembly

### Board Preparation
Making these changes is entirely optional. By default the board is designed to have the `RP2040-Zero` to be always powered. When powering by USB this is unavoidable, as we cannot cut-off off the USB power to the `RP2040` from within the radio. When powering with an external DC power supply this mode may also be acceptable or even desireable. However when powering from battery, it may be preferred to turn power to the `RP2040-Zero` off, to maximize battery life. The DFPlayer and amplifier always have their power controlled via the power switch in the potentiometer. The instructions below describe how to configure the board so that the power switch also cuts power to the `RP2040-Zero`. (This process is entirely reversable, if you change your mind later)

**WARNING:** it should be noted that when the board is powered via the battery or external DC power supply, the USB cable should never be connected to the `RP2040-Zero`, as there is no protection from back-powering on the USB connection. This could damage the `RP2040` module, or even your host computer. If you need to connect the USB to update the firmware, you should remove the `RP2040` moule from the PCB first. The one case where it is safe to connect the USB, and still be connected to the PCB, is if the board has been configured for "full power-off" as described below, and the radio is in the off position. As then the `RP2040` and other components are disconnected from the external supply and battery.

#### Configuring for full power-off
These instructions are for configuring the board to fully power-off the `RP2040` when the radio is off, for lower power operation when on battery.

1. Locate the 4 cuttable jumpers `JP1` - `JP4` on the bottom of the board<br>![alt text][conf1]
2. Cut the links between pads 1 & 2 on `JP1` and `JP2`, and the links betwee the two pads of `JP4`<br>![alt text][conf2]
3. Bridge with solder across pads 2 and 3 of `JP1`, and `JP2` as well as across the two pads of `JP3`<br>![alt text][conf3]

When done the links should look as follows

![alt text][conf4]

#### Configuring for MCU always-on (default configuration)
These instructions are for how to revert back to the default operation of the `RP-2040` always being powered.

1. Locate the 4 cuttable jumpers `JP1` - `JP4` on the bottom of the board<br>![alt text][conf1]
2. clean off the solder links between pads 2 & 3 on `JP1` and `JP2`, and the links betwee the two pads of `JP3`<br>![alt text][conf5]
3. Bridge with solder across pads 1 and 2 of `JP1`, and `JP2` as well as across the two pads of `JP4`<br>![alt text][conf6]

When done the links should look as follows

![alt text][conf7]

[conf1]: ./assembly-renderings/zbvr-pwb-v1-jmp-loc.png "PCB Rendering, showing locations for jumpers on bottom of PCB"
[conf2]: ./assembly-renderings/zbvr-pwb-v1-jmp-cut.png "PCB Rendering, showing locations for jumper links to cut"
[conf3]: ./assembly-renderings/zbvr-pwb-v1-jmp-bat.png "PCB Rendering, showing locations for jumper pads to bridge"
[conf4]: ./assembly-renderings/zbvr-pwb-v1-jmp-bat-fin.png "PCB Rendering, showing the bridged jumpers for battery operation"
[conf5]: ./assembly-renderings/zbvr-pwb-v1-jmp-clean.png "PCB Rendering, showing locations for jumper pads to clear of solder links"
[conf6]: ./assembly-renderings/zbvr-pwb-v1-jmp-usb.png "PCB Rendering, showing locations for jumper pads to bridge"
[conf7]: ./assembly-renderings/zbvr-pwb-v1-jmp-usb-fin.png "PCB Rendering, showing the bridged jumpers for always-on operation"

---

### PCB Soldering

The general process for soldering the PCB will consist of moving from the shortest height components to the tallest. As such, for the components we have, our general order will be.

- Small Capacitors
- Diodes
- DC Power and Battery connectors
- Large Capacitors
- Fuse and Regulator

If using the soldering jig, you will want the spring loaded plate to be installed for the remainder of the steps.

##### Blank PCB - Top / Component Side

![Blank PCB Rendering - Top/Component Side](./assembly-renderings/zbvr-pwb-v1-blank-t.png)

##### Blank PCB - Bottom / Solder Side

![Blank PCB Rendering - Bottom/Solder Side](./assembly-renderings/zbvr-pwb-v1-blank-b.png)

##### Populated "Standard" PCB
To use this guide, your board should already be populated as follows. Note you may have the additional "errata" capacitor, not shown here. The errata capacitor has no negative effect, and can remain.

![Standard PCB Rendering - Top/Component Side](./assembly-renderings/zbvr-pwb-v1-pre.png)

#### General

When installing components with long leads (resistors and capacitors), you can bend the leads slightly out (away from the centre of the part) or in (towards the centre of the part). This will help prevent the part from falling out when you flip the board over.

![Photo showing leads bent out](/docs/assets/Res-Bend-Out.jpg) ![Photo showing leads bent in](/docs/assets/Res-Bend-In.jpg)

---

### Small Capacitors

Since we only have the 2 total small capacitors we can do them all at the same time. Also note that these capacitors do not have a defined polarity, so the orientation of them in the PCB does not matter.

1. 100nF/104: C7, C8 (0.1uF) <br>![alt text][Cap-104]

At this point your board all the small capacitors are instelled. Put the board into the holder, Solder the newly installed capacitors, and clip the excess leads off.

[Cap-104]: ./assembly-renderings/zbvr-pwb-v1-cap-100n.png "PCB Rendering, showing locations for 100nF capacitors"

### Diodes

The next tallest compnent on  the board will be the 2 diodes. Unlike the resistors and capacitors we have installed so far, diodes have a polarity/orientation. So we do need to pay attention to the orientation of the part when we install it. Yuo can use the bending aid here to prebend the leads for the diode. In this case use the rear/larger end of the jig.

1. Schottky Diode: D1 and D2 <br>![alt text][diode]

Note the white marking on the PCB on the one side of the rectangle. This white marking corresponds to the white marking on the component body.

![alt text][diode-1]![alt text][diode-2]

Once the diodes are soldered, and clipped, your board should look like this

![alt text][diode-fin]

[diode]: ./assembly-renderings/zbvr-pwb-v1-diode.png "PCB Rendering, showing locations for the diodes"

[diode-1]: /docs/assets/detail/diode-blank.png "close up showing silkscreen marking for the diode"
[diode-2]: /docs/assets/detail/diode-detail.png "close up showing the markings on the diode"
[diode-fin]: ./assembly-renderings/zbvr-pwb-v1-diode-fin.png "image of board with diodes, soldered"

### Barrel Connector
Next in line is the barrel jack for the DC power input. Easiest here is to just hold it in place with one finger as you solder one pin. Be sure to try and square it up as much as possible with the edge of the PCB, before soldering the other 2 pins.

1. DC Barrel: J7  <br>![alt text][Con-PJ]

[Con-PJ]: ./assembly-renderings/zbvr-pwb-v1-con-pj.png "PCB Rendering, showing location for the DC barrel connector"

### Battery Connector
Next in line is the our last connector, the 3 pin JST VH Connector for the battery module. Easiest here is to just hold it in place with one finger as you solder one pin. Pay attention to the orientation of the connector.

1. JST-VH3: J8 <br>![alt text][Con-VH3]

The installed connector should look like this

![alt text][Con-VH]

[Con-VH3]: ./assembly-renderings/zbvr-pwb-v1-con-vh3.png "PCB Rendering, showing location for the VH3 connector"
[Con-VH]: /docs/assets/detail/zbvr-pwb-v1-vh-orient.png "PCB Rendering, showing orientaton for the VH connectors"


### Electrolytic Capacitors

The next tallest components are the 10uF electrolytic capacitor, and the 47uF electrolytic capacitors. Unlike the capacitors, and resistors, we did before. This capacitor has a defined orientation and must be installed in the correct orientation. The soldering process remains the same as the resistors, except we can't use the jig here. 

Note the white marking on the PCB on the one side of the circle

![alt text][Cap-1]![alt text][Cap-2]

The white stripe with the `-` on the side of the capacitor must align with the white marking on the board.

1. 47uF: C5, C6 <br>![alt text][Cap-47u]

Once the cap is soldered, and clipped, your board should look like this

![alt text][cap-fin]

[Cap-47u]: ./assembly-renderings/zbvr-pwb-v1-cap-47u.png "PCB Rendering, showing location for the 47uF capacitors"

[Cap-1]: /docs/assets/detail/cap-blank.png "close up showing silkscreen marking for the capacitor"
[Cap-2]: /docs/assets/detail/cap-detail.png "close up showing the markings on the capacitor"
[cap-fin]: ./assembly-renderings/zbvr-pwb-v1-cap-fin.png "image of board with capacitor, soldered"

### PTC Resettable Fuse

Next in line is the PTC resettable fuse. This one can be hard to spot, but is located between the two diodes `D1` and `D2`. Like the small caps and resistors, this component has no polarity.

1. PTC Fuse: F1  <br>![alt text][fuse]

[fuse]: ./assembly-renderings/zbvr-pwb-v1-fuse.png "PCB Rendering, showing location for the PTC fuse"

### Voltage Regulator

Our final, and tallest component is the DC-DC voltage regulator. PAy attention to the orientation of this module, as installing it backwards and applying power, will cause it to be damaged.

1. DC-DC Regulator: U1  <br>![alt text][reg]

Once the regulator is soldered, and clipped, your board should look like this

![alt text][solder-fin]

[reg]: ./assembly-renderings/zbvr-pwb-v1-reg.png "PCB Rendering, showing location for the DC-DC regulator"

[solder-fin]: ./assembly-renderings/zbvr-pwb-v1-fin.png "image of board with all components"

---
## FIN!
At this point, before powering the board, you should visually inspect all your soldered joints to make sure you didn't miss any, or that there are no shorts between pins. If you must touch up, you can use the soldering jig, without the spring-plate, to cradle the board (without modules) for you. If you have a meter, you can test for shorts between adjacent pins and continuity between source and destination points (you'll need to read the schematic to determine the from-to points to measure). 

Note if you are planning to use a battery you will want to follow [battery pack module](/docs/Battery%20Module%20Assembly%20Guide) as well, to build your pack.


![alt text][fin]

[fin]: /docs/assets/zbvr-pwb-v1-renders/zbvr-pwb-v1-iso-full.png "assembled radio board"
