# Full PCB Assembly Guide

![alt text][begin]

So you've bought the PCB, and a pile of parts, now what? Now the fun begins! 

This guide is intended for beginners, but is not a tutorial on how to solder. There are plenty of good resources out there already for that. Instead this guide will just walk through the process of populating the board. Intermediate and advanced readers will likely want to just go from the [schematics][1]. Note that many of the components installed ehre are marked as "Do Not Assemble" on the PCB, as the "standard" configuration is the default.

Note that this guide will produce a board that is populated to be essentially equivalent to what Zion featured in his original videos with the breadboard, with some additional chages. This version incliudes components needed to support an exteranl power supply and/or the internal [battery pack module](/docs/Battery%20Module%20Assembly%20Guide) If you are building the configuration featured in Zion's original videos, without battery support, you want to follow the [Standard PCB Guide](/docs/Standard%20PCB%20Assembly%20Guide)

[1]: /assets/zbvr-pwb-v1-a-sch.pdf
[begin]: /docs/assets/pwb-blanks.jpg "blank radio PCB boards"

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

- 2x 100 ohm resistor (`CF14JT100R`)
- 4x 1K resistor (`CF14JT1K00`)
- 3x 2K resistor (`CF14JT2K00`)
- 1x 4K7 resistor (`CF14JT4K70`)
- 2x 10K resistor (`CF14JT10K0`)
- 1x 10nF capacitor (`103` / 10000pF - `C320C103K5R5TA`)
- 4x 100nF capacitor (`104` / 0.1uF - `C320C104K5R5TA`)
- 1x 10uF Capacitor (`50YXM10MEFR5X11`)
- 2x 47uF Capacitor (`25YXM47MEFR5X11`)
- 2x 3A Schottky Diode (`1N5820-E3/54`)
- 1x PTC 1.85A Self-Resetting Fuse (`30R185UU`)
- 1x DC-DC Converter 5V/8W (`OKI-78SR-5/1.5-W36-C`)
- 2x JST PH series 2 pin connector (`B2B-PH-K-S`)
- 1x JST XH series 2 pin connector (`B2B-XH-A`)
- 1x JST XH series 3 pin connector (`B3B-XH-A`)
- 1x JST XH series 5 pin connector (`B5B-XH-A`)
- 1x JST VH series 3 pin connector (`B3P-VH`)
- 1x 1x4 pin female header (`PPTC041LFBN-RC`) *
- 1x 1x5 pin female header (`PPTC051LFBN-RC`)
- 1x 1x6 pin female header (`PPTC061LFBN-RC`) *
- 2x 1x8 pin female header (`PPTC081LFBN-RC`)
- 2x 1x9 pin female header (`PPTC091LFBN-RC`)
- 1x DC Power JAck 2.1mm centre (`54-00166`)

***Note:*** Items Marked with the `*` are intended for the `DFR0119-O` amplifier module in my DigiKey Bill of Materials. If you are using the generic `PAM8403` based amplifier from Amazon (or other source) that is in the original Zion Brock Bill of Materials, replace the two marked items with the following:
-  3x 1x2 pin female header (`PPTC021LFBN-RC`)
-  1x 1x3 pin female header (`PPTC031LFBN-RC`)

#### Plugged in Modules

- 1x `RP2040-Zero` microcontroller module
- 1x `DFR0299` DFRobot DFPlayer-Mini module
- 1x `DFR0119-O` DFRobot PAM8403 amplifier module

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

[2]: https://www.digikey.com/en/mylists/list/RAMKQWNZRU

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

### Module Headers

Before we begin on the PCB itself, now is a great time to take advantage of the blank PCB to act as a jig to help align the headers that need to be soldered on the modules. So if any of your modules (RP-Zero, DFPlayer, or amplifier) came without the header pins pre-soldered, now is the time to do it.

1. Start by installing the blank PCB, component side up, into the 3D printed PCB holder -- without the spring-plate installed. <br>![alt text][mod1]
2. If you have a single long header strip, you need to cut it into the required lengths at the notches. You can use your wire cutters for this. <br>![alt text][hdr1]![alt text][hdr2]
3. Drop the header pins into the corresponding holes on the PCB, long side down. <br>![alt text][mod2]
4. Place the module over the pins <br>![alt text][mod3]
5. Solder the pins. <br>![alt text][mod4]

Do this for all your modules that need to have pins soldered. Having the pins-pre-soldered on the modules will come in handy later.

Set the modules aside for now.

[mod1]: /docs/assets/mod1.jpg "Blank PCB in holder"
[mod2]: /docs/assets/mod2.jpg "Blank PCB in holder with header pins installed"
[mod3]: /docs/assets/mod3.jpg "Blank PCB in holder with header pins and module in place"
[mod4]: /docs/assets/mod4.jpg "Blank PCB in holder with header pins soldered on module"
[hdr1]: /docs/assets/hdr1.jpg "uncut header row"
[hdr2]: /docs/assets/hdr2.jpg "header cut into various lengths"

---

### PCB Soldering

The general process for soldering the PCB will consist of moving from the shortest height components to the tallest. As such, for the components we have, our general order will be.

- Resistors
- Small Capacitors
- Diodes
- Speaker Connectors
- Front Panel Connectors (Pot, LED, Button)
- Module Headers
- DC Power and Battery connectors
- Large Capacitors
- Fuse and Regulator

If using the soldering jig, you will want the spring loaded plate to be installed for the remainder of the steps.

##### Blank PCB - Top / Component Side

![Blank PCB Rendering - Top/Component Side](./assembly-renderings/zbvr-pwb-v1-blank-t.png)

##### Blank PCB - Bottom / Solder Side

![Blank PCB Rendering - Bottom/Solder Side](./assembly-renderings/zbvr-pwb-v1-blank-b.png)

#### General

When installing components with long leads (resistors and capacitors), you can bend the leads slightly out (away from the centre of the part) or in (towards the centre of the part). This will help prevent the part from falling out when you flip the board over.

![Photo showing leads bent out](/docs/assets/Res-Bend-Out.jpg) ![Photo showing leads bent in](/docs/assets/Res-Bend-In.jpg)

---

### Resistors

While we don't have a huge number of resistors, they are all contained in a pretty close area, as such we'll solder the resistors in 2 phases to keep from having too many long leads getting in our way. You may want to use the bending jig to bend the resistor leads before inserting into the board. If you bulk pre-bend them, just be sure to keep track of which is which. Also note that resistors do not have a defined polarity, so the orientation of them in the PCB does not matter.

##### Vertical Group
To keep things easy, we'll group the resistors by overall orientation, we'll tackle the vertical ones first.

1. 1K: R1, R4, R5, R7 <br>![alt text][ResV-1K]
2. 4K7: R10 <br>![alt text][ResV-4K7]
3. 10K: R9 <br>![alt text][ResV-10K]

At this point all the vertical resistors are installed. Put the board into the holder, Solder the installed resistors, and clip the excess leads off.

[ResV-1K]: ./assembly-renderings/zbvr-pwb-v1-res-1k.png "PCB Rendering, showing locations for 1K resistors"
[ResV-4K7]: ./assembly-renderings/zbvr-pwb-v1-res-4k7.png "PCB Rendering, showing location for 4K7 resistor"
[ResV-10K]: ./assembly-renderings/zbvr-pwb-v1-res-10k-v.png "PCB Rendering, showing location for 10K resistor"

##### Horizontal Group

Now we're going to repeat the process for the horizontally aligned resistors

1. 2K: R2, R3, R6 <br>![alt text][ResH-2K]
2. 10K: R8 <br>![alt text][ResH-10K]
3. 100R: R13, R14 <br>![alt text][ResH-100R]

At this point all remaining resistors have been installed. Put the board into the holder, Solder the installed resistors, and clip the excess leads off.

[ResH-2K]: ./assembly-renderings/zbvr-pwb-v1-res-2k.png "PCB Rendering, showing locations for 2K resistors"
[ResH-10K]: ./assembly-renderings/zbvr-pwb-v1-res-10k-h.png "PCB Rendering, showing location for 10K resistor"
[ResH-100R]: ./assembly-renderings/zbvr-pwb-v1-res-100r.png "PCB Rendering, showing locations for 100R resistors"

### Small Capacitors

Since we only have the 5 total small capacitors we can do them all at the same time. The process here is the same as with resistors. Note that like resistors, these small ceramic capacitors do not have a specific polarity, and can be soldered in either orientation.

1. 10nF/103: C1 (10,000pF) <br>![alt text][Cap-103]
2. 100nF/104: C2, C3, C7, C8 (0.1uF) <br>![alt text][Cap-104]

At this point your board all the small capacitors are instelled. Put the board into the holder, Solder the installed capacitors, and clip the excess leads off.

[Cap-103]: ./assembly-renderings/zbvr-pwb-v1-cap-10n.png "PCB Rendering, showing location for 10nF capacitor"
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


### Speaker Connectors

The next step up in component height are the speaker connectors. In this case the connectors are self gripping, so we don't need the jig. Just press the connectors in, flip the board over, and solder the pins. We also don't need to clip the pins for these, or any of the connectors going forward. Please note the connector orientation in the photo below before soldering.

1. JST-PH2: J4, J5 <br>![alt text][Con-PH2]

The installed connectors should look like this

![alt text][Con-PH]

[Con-PH2]: ./assembly-renderings/zbvr-pwb-v1-con-ph2.png "PCB Rendering, showing locations for the PH2 connectors"

[Con-PH]: /docs/assets/detail/zbvr-pwb-v1-ph-orient.png "PCB Rendering, showing orientation for the PH connectors"

### Front Panel Connectors

The next step up in component height are the front panel control connectors. In this case the connectors are not self gripping. Please note the connector orientation in the photo below before soldering.

1. JST-XH2: J3 <br>![alt text][Con-XH2]
2. JST-XH3: J1 <br>![alt text][Con-XH3]
3. JST-XH5: J2 <br>![alt text][Con-XH5]

The installed connectors should look like this

![alt text][Con-XH]

**Note:** If using the soldering aid, things are a bit trickier. As the connectors are loose it can be difficult to flip the board over and put it in the jig. Another problem is due to the fact all the connectors are on one side, the jig won't put a flat/even force on them. Instead it tends to push them to the side. To sole this you can use the lead bending jig as a wedge on the opposite side to balance out the plate before soldering.

***Tip:*** Alternatively, and probably easier here, is to just solder each connector individually outside the jig, using your finger to hold the connector flat to the board as you solder one of the pins to tack it in place. Once all are tacked in, you can proceed to solder the rest of the pins.

[Con-XH2]: ./assembly-renderings/zbvr-pwb-v1-con-xh2.png "PCB Rendering, showing location for the XH2 connector"
[Con-XH3]: ./assembly-renderings/zbvr-pwb-v1-con-xh3.png "PCB Rendering, showing location for the XH3 connector"
[Con-XH5]: ./assembly-renderings/zbvr-pwb-v1-con-xh5.png "PCB Rendering, showing location for the XH5 connector"
[Con-XH]: /docs/assets/detail/zbvr-pwb-v1-xh-orient.png "PCB Rendering, showing orientaton for the XH connectors"

### Module Connectors

Next up are the female headers for each of the modules on the board. These can be a bit floppy, as such I recommend installing the modules into the headers temporarily in order to steady and position them while you tack the headers to the board. Now you won't be able to put the board in the jig with the modules installed. Instead, solder a single pin from each of the header strips for each module to lock them in place. Carefully remove the module. Once all the module headers are installed, then put the board back in the jig and proceed to solder the remaining pins.

Note that the individual header strip designators `MxJxx` are not labelled on the PCB, only the modules themselves `Mx`, but it should be pretty obvious where each goes.

#### M1 - RP2040-Zero Connectors

The RP2040-Zero needs 3 connectors. Two 9pin, and one 5 pin.

1. M1 9 pin: M1J1, M1J3  <br>![alt text][M1-HDR9]
2. M1 5 pin: M1J2 <br>![alt text][M1-HDR5]

***Tip:*** Install the RP2040-Zero module to hold the connectors steady, flip the board and solder one or two pins from each of the 3 header strips to lock them in place. Then carefully remove the RP2040-Zero before soldering the remaining pins.

[M1-HDR9]: ./assembly-renderings/zbvr-pwb-v1-con-m1-9p.png "PCB Rendering, showing locations for the M1 9-pin headers"
[M1-HDR5]: ./assembly-renderings/zbvr-pwb-v1-con-m1-5p.png "PCB Rendering, showing location for the M1 5 pin header"

#### M2 - DFPlayer Connectors

The DFPlayer-mini needs two 8-pin connectors.

1. M2 8 pin: M2J1, M2J2  <br>![alt text][M2-HDR8]

[M2-HDR8]: ./assembly-renderings/zbvr-pwb-v1-con-m2-8p.png "PCB Rendering, showing locations for the M2 8-pin headers"

***Tip:*** Install the DFPlayer module to hold the connectors steady, flip the board and solder one or two pins from each of the 2 header strips to lock them in place. Then carefully remove the DFPlayer before soldering the remaining pins. 

#### M3/M4 - Amplifier Connectors

At this point we come to a slight fork in the road. The board has been designed to support either the `DFR0119-O` amplifier module from DFRobot/DigiKey, or the generic `PAM8403` amplifier module from Amazon (or other sources). If you plan to use the DFRobot amplifier module from the PCB BOM, Follow the [M3 Amplifier](#m3-amplifier) instructions. If you plan to use the generic `PAM8403` amplifier module from Amazon, proceed to the [M4 Amplifier](#m4-amplifier) section.

##### M3 Amplifier
If you are using the standard amplifier from Digikey/DF Robot then follow this section.

1. M3 6 pin: M3J1  <br>![alt text][M3-HDR6]
2. M3 4 pin: M3J2  <br>![alt text][M3-HDR4]

***Tip:*** Install the amplifier module to hold the connectors steady, flip the board and solder one or two pins from each of the 2 header strips to lock them in place. Then carefully remove the amplifier before soldering the remaining pins. 

Continue with [Barrel Connector](#barrel-connector) below.

[M3-HDR6]: ./assembly-renderings/zbvr-pwb-v1-con-m3-6p.png "PCB Rendering, showing location for the M3 6-pin header"
[M3-HDR4]: ./assembly-renderings/zbvr-pwb-v1-con-m3-4p.png "PCB Rendering, showing location for the M3 4-pin header"

##### M4 Amplifier
If you are using the alternate amplifier from Amazon then follow this section.

1. M4 3 pin: M4J1  <br>![alt text][M4-HDR3]
2. M4 2 pin: M4J2, M4J3, M4J4  <br>![alt text][M4-HDR2]

***Tip:*** Install the amplifier module to hold the connectors steady, flip the board and solder one or two pins from each of the 4 header strips to lock them in place. Then carefully remove the amplifier before soldering the remaining pins. 


Continue with [Barrel Connector](#barrel-connector) below.

[M4-HDR3]: ./assembly-renderings/zbvr-pwb-v1-con-alt-m4-3p.png "PCB Rendering, showing location for the M4 3-pin header"
[M4-HDR2]: ./assembly-renderings/zbvr-pwb-v1-con-alt-m4-2p.png "PCB Rendering, showing locations for the M4 2-pin headers"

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


1. 10uF: C4 <br>![alt text][Cap-10u]
2. 47uF: C5, C6 <br>![alt text][Cap-47u]


Once the cap is soldered, and clipped, your board should look like this

![alt text][cap-fin]

[Cap-10u]: ./assembly-renderings/zbvr-pwb-v1-cap-10u.png "PCB Rendering, showing location for the 10uF capacitor"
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
Congratulations on making it this far, you now have a fully populated PCB for the Vintage Radio. At this point, before powering the board, you should visually inspect all your soldered joints to make sure you didn't miss any, or that there are no shorts between pins. If you must touch up, you can use the soldering jig, without the spring-plate, to cradle the board (without modules) for you. If you have a meter, you can test for shorts between adjacent pins and continuity between source and destination points (you'll need to read the schematic to determine the from-to points to measure). 

All that's left to do for the PCB now is install the modules, and program the micro. Be sure to check the [Wiring Harness Assembly Guide](/docs/Wiring%20Harness%20Assembly%20Guide) to complete the wiring for the radio.

Note if you are planning to use a battery you will want to follow [battery pack module](/docs/Battery%20Module%20Assembly%20Guide) as well, to build your pack.


![alt text][fin]

[fin]: /docs/assets/zbvr-pwb-v1-renders/zbvr-pwb-v1-iso-full.png "assembled radio board"
