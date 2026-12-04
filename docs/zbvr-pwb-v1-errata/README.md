# Standard PCB Errata

![alt text][begin]

A minor design error exists in that the voltage can dip too low when the radio is turned on via the potentiometer, resulting in an unexpected reset of the microcontroller. This is due to the high inrush current going to the previously unpowered part of the circuit with the DFPlater and amplifier. To address this I recommend soldering a 100uF electrolytic (`16YXJ100M5X11` - Digikey: 1189-2195-ND, or similar) between the 5V and Gnd pins of the GPIO connector (J10) located between the RP-Zero and the DFPlayer. Note that like the 10uF capacitor installed above, this capacitor is also polarized, and so must be installed in the correct orientation.  


[begin]: /docs/assets/final-assy.jpg "Populated Standard configuration ZBVR board"

---

## Materials

### Soldered Components

- 1x 100uF Capacitor (`16YXJ100M5X11`)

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

---

## Assembly

### General

When installing components with long leads (resistors and capacitors), you can bend the leads slightly out (away from the centre of the part) or in (towards the centre of the part). This will help prevent the part from falling out when you flip the board over.

![Photo showing leads bent out](/docs/assets/Res-Bend-Out.jpg) ![Photo showing leads bent in](/docs/assets/Res-Bend-In.jpg)

### Steps

Before starting your board should look as follows, with the modules removed. (it may look a little different around `M3/M4` depending on which amplifier you are using)

![alt text][errata-pre] 

Locate the `5V` and `GND` pins on `J10`, as there is no *proper* footprint for this capacitor on the board.

![alt text][errata-loc] 

Install the 100uF, be sure to pay attention to the orientation. The pin on the side of the capacitor with the white marking must go to `GND`

![alt text][errata-cap]

Once the cap is soldered, and clipped, your board should look like this

![alt text][errata-fin]

[errata-pre]: /docs/zbvr-pwb-v1-errata/assembly-renderings/zbvr-pwb-v1-errata-pre.png "PCB Rendering, showing standard configuration PCB"
[errata-loc]: /docs/zbvr-pwb-v1-errata/assembly-renderings/zbvr-pwb-v1-errata-cap-loc.png "PCB Rendering, showing location for the 100uF capacitor"
[errata-cap]: /docs/zbvr-pwb-v1-errata/assembly-renderings/zbvr-pwb-v1-errata-cap.png "PCB Rendering, showing location for the 100uF capacitor"
[errata-fin]: /docs/zbvr-pwb-v1-errata/assembly-renderings/zbvr-pwb-v1-errata-fin.png "PCB Rendering, showing orientation for the 100uF capacitor"

---
## FIN!
That's it. You're board should noew work properly when turned on and off, even when connected to your computer.

![alt text][fin]

[fin]: /docs/zbvr-pwb-v1-errata/assembly-renderings/zbvr-pwb-v1-errata-done.png "PCB Rendering, showing completed PCB with errata"
