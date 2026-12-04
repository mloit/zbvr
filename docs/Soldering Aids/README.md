# Soldering Aids Assembly and Usage Guide

This guide covers printing, assembling, and using the assembly aids for assembling the ZBVR PCB.

- [Lead Bending Tool](#lead-bending-tool)
- [PCB Holder](#pcb-holder)

---

## Lead Bending Tool

![alt text][bendaid]

The Bending aid is designed to allow for accurately bending the leads of 1/4W resistors for a standard 0.4in hole spacing. The jig thickness is also such that if the leads are cut flush with the bottom, it should be just about perfect for a standard 1.6mm (0.064in) PCB. Though I would recommend trimming after soldering.

The bending jig is on the plate in the `.3MF` print profile for [assembly-jigs][3]
or the `STL` can be [downloaded directly](/assets/soldering-aids/bend-aid-new.stl).

**Note:** that these are the same models as are on the radio project page over on [MakerWorld][4]. 

The Smaller slot in the front of the tool is for resistors, while the larger rear slot is for the diodes used on the PCB.

![alt text][bend1]
![alt text][bend2]

[bendaid]: ./assets/bend-aid.jpg "component lead bending jig"
[bend1]: ./assets/bend1.jpg "resistor in bending jig"
[bend2]: ./assets/bend2.jpg "resistor in bending jig, with bent leads"
---

## PCB Holder

![alt text][pcbaid]

The PCB holding jig is intended to work like a 3rd hand, helping to support components as you are soldering. 

All the parts for the PCB holder jig are on the plate in the `.3MF` print profile for [assembly-jigs][3]
or the individual  `STL` files can be downloaded:

- [main holder](/assets/soldering-aids/soldering-aid.stl) qty: 1
- [clip](/assets/soldering-aids/soldering-aid-clip.stl) qty: 2
- [plate](/assets/soldering-aids/soldering-aid-plate.stl) qty: 1
- [spring](/assets/soldering-aids/soldering-aid-spring.stl) qty: 2

**Note:** that these are the same models as are on the radio project page over on [MakerWorld][4]. 

The clips simply slide into their respective grooves on the main holder body. (Photos are of an earlier prototype that was asymmetrical, the download is completely symmetrical in its design)

![alt text][pcbaid1]

To assemble the plate, the 2 springs need to be glued to the plate in the provided divots. You may need to file off any elephants foot, and the corners of the nub on the spring for it to sit firm and flat in the plate feature. Simply put a drop of CA glue in the divot and then press in the nub of the spring. (Photos are of an earlier prototype that was asymmetrical, the download is completely symmetrical in its design)

![alt text][pcbaid2]
![alt text][pcbaid3]

[pcbaid]: ./assets/pcb-aid.jpg "PCB aid with plate"
[pcbaid1]: ./assets/holder.jpg "PCB aid with clips in place"
[pcbaid2]: ./assets/blankplate.jpg "PCB aid plate, no springs installed"
[pcbaid3]: ./assets/plate.jpg "PCB aid plate with springs in place"


[3]: /assets/assembly-jigs.3mf
[4]: https://makerworld.com/en/models/2163838-my-vintage-radio-offline-am-style-music-player
