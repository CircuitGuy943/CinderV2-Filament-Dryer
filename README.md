# Cinder - A filament dryer!

[![License](https://img.shields.io/github/license/CircuitGuy943/CinderV2-Filament-Dryer)](https://github.com/CircuitGuy943/CinderV2-Filament-Dryer/blob/main/LICENSE.md)
&nbsp;
[![Hack Club Funded](https://img.shields.io/badge/Hack_Club-Funded-EC3750?style=flat&logo=hackclub&logoColor=EC3750)](https://hackclub.com/)
&nbsp;
![Status](https://img.shields.io/badge/Status-In_Development-orange?style=flat)
&nbsp;
[![Last commit](https://img.shields.io/github/last-commit/CircuitGuy943/CinderV2-Filament-Dryer?style=flat)](https://github.com/CircuitGuy943/CinderV2-Filament-Dryer/commits/main/)
&nbsp;
[![GitHub stars](https://img.shields.io/github/stars/CircuitGuy943/CinderV2-Filament-Dryer?style=flat&color=yellow)](https://github.com/CircuitGuy943/CinderV2-Filament-Dryer/stargazers)

3. What Cinder is, why you built it, and what you wanted to improve over your previous dryer. Put your best render or finished-build photo here.
4. What is finished, what has been tested, and what still needs work. Distinguish planned features from working ones.
5. Explain the path of the air and filament, how the heaters and fans work together, and how the controller uses sensor readings. A labeled diagram would help.
6. Specifications	Dimensions, supported spool sizes, power requirements, heater power, and other confirmed specifications. Label design targets separately from measurements.
7. An overview of the tools, skills, materials, and steps needed to build one.
8. Bill of materials	Parts, quantities, exact part numbers, supplier links, and approximate costs. Include screws, inserts, connectors, and wiring.
9. Printing and fabrication	Which files to print, material choices, orientation, supports, tolerances, and any laser-cut parts. Include settings you actually tested.
10. Assembly	Numbered instructions with photos or renders, covering the enclosure, spool mechanism, heaters, fans, and electronics.
11. Electronics and wiring	PCB overview, schematic, connector labels, wiring diagram, pin assignments, supply requirements, and board revisions.
12. Firmware and setup	How to build and flash the firmware, required tools or libraries, configuration, and sensor calibration.
13. Using Cinder	What the buttons and display do, how to load filament, start a drying cycle, and stop the machine.
14. Safety	Heater mounting, electrical protection, temperature limits, and any implemented fault handling. Be clear about protections that are still planned or untested.
15. Known issues and troubleshooting	Problems you have found, symptoms others might encounter, workarounds, and fixes.
16. Use of clip connectors
17. Talk about how there is a space for silica gel packets but also about how the gaps in the cages may cause them to slip out or hit the fan blades.
18. Talk about the new grills
185. Add assembled and real life PCB pictures
19. Find best 3d printer filament in terms of SHC and melting point.
20. CAD Model explanation. It contains both split and non split sections.

Code to-do-list:
1. Add filament preset for temperature


## Contents 

- [Overview](#overview)
    - [Features](#features)
    - [CAD Design](#cad-design)
        - [Expanding Spool Holder Design](#expanding-spool-holder-design)
        - [PCB Design](#pcb-design)
    - [Firmware](#firmware)
    - [Future Improvements](#future-improvements)
- [Make your own!](#make-your-own)
    - [Bill of materials](#bill-of-materials)
    - [Printing](#printing)
    - [Electronics & Wiring](#electronics--wiring)
    - [Assembly](#assembly)
- [Gallery](#gallery)



## Overview
<img align="right" src="Pictures\Final Pictures\Clear\render-open.png" alt="CAD image" width="400"/>

Cinder is a complete filament dryer formed from 2 seperate 45W heaters. It features slots for 3 5020 fans with pockets for siliga gel pouches to aid in drying performance. Combines two NCP thermistors with an SHT40 module to accurately read and record internal temperature and humidity levels while maintaing safe levels below the recommended printing plastic temperature. The total 90W ensures a very quick and agile heating profile to quickly dry filament. By reducing heat up times and rapidily drying filament this ensures less energy is wasted through heat diffusion to the surroundings. The control panel also features a 128x64 I2C powered OLED as the main display with 3 buttons and a rotary encoder to code/adjust any inputs for material/temperatures.

The build itself is designed to aesthetically pleasing with orange flame accents on the side. To make up for the instability of the elongated shape the design also includes an extendible leg at the back to support the model when free-standing. It also utilizies a special, seperately designed expanding rack design to adjust the spool holder dimensions, this in turn ensures that multiple spool sizes can be accomodated without risk of scraping against the heater flex-pcb. The lid of the model flips open upwards and back togethor with the front control panel on a pin hinge at the rear end. Designed to be easily printable with a frame split into seperate 210x210mm pieces to accomodate most 3D printers.

There is also space for a custom stepper-motor powered filament extruder to aid filament out of the heater. This includes a filament extrusion rate feedback integration that automatically controls the filament push rate. However this was discontinued due to the difficulty of making such a system reliable.
<br clear="all">



### Features:
---

Ask AI how to expand

- I2C 128x64 OLED display
- 2x NCP Thermistor support
- SHT4x support
- Fan support (3x 5020 slots, with PWM)
- 90W max heating power support (with PWM)
- Pouches for Silica Gel packets
- Automatic locking system for holding spools with variable arm diameter
<br clear="all">


### CAD Design:
---
<br clear="all">



### Expanding Spool Holder Design:
---
<br clear="all">



### PCB Design:
---
<img src="Pictures\PCB\main_schematic3.png" alt="Image of main PCB Circuit" width=520/> <img src="Pictures\PCB\flex_heater_schematic.png" alt="Image of main PCB Circuit" width=274/>

***Note**: Most of these component choices are based on the lowest possible cost/ease of assembly at home. Not efficiency. Feel free to modify the PCB*

At the centre of the mainboard is the RP2040-Zero board used as the main microcontroller. For power, a main XT60 connector provides the 19V supply to the entire board and a seperate breakoff goes to a pre-made 5V regulator component (This is safer current wise than an LDO but cheaper than a custom buck converter).

This, combined with GPIO 28/29 GPIO pins powering two IPD33CN10N MOSFETs forms the power connection for the heater and fans. GPIO 12-27 then connects the EC11 Encoder and the keyboard pushbuttons responsible for input. And last but not least, the I2C channel on GPIO 0/1 connects to the SHT4x and the OLED display. There is also circuitry for a stepper motor chip included but this is *untested* so I would advice caution using it unless the circuit is verified.

There is also a specially designed Flex Heater PCB using JLCPCB's auto design service. This automatically builds a heating element trace layout for specific dimensions and target resistance. The substrate was also chosen to provide the easiest adhesion/flexibilty around the 3d printed parts. The file I prepared contained the dimensions, power connectors and the traces for the NCP thermistors that sit directly on the flex heater to provide a speedy realtime temperature safety control.

For routing the PCB, I mostly had to be careful with the high power traces for the heater, I made sure to use copper areas when possible and calculated thick enough traces to leave plenty of current leeway. The rest of the placement of components is mostly to make the control panel coherent and the wiring slightly easier. I also regret not adding JST connectors, as that would've made my life SO MUCH easier not having to solder connections considering the amount of troubleshooting that was done.


<img src="Pictures\PCB\pcb_front_v2.png" alt="Image of main PCB Circuit" width=390/> <img src="Pictures\PCB\pcb_back_v2.png" alt="Image of main PCB Circuit" width=390/>
<img src="Pictures\PCB\flex_heater_pcb1.png" alt="Image of main PCB Circuit" width=785/>

<br clear="all">



### Firmware:
---
<br clear="all">



### Future Improvements:
---
There were many design issues I found during assembly and use. Some of them were pretty small and quickly fixable whereas others were more or less a redesign the whole thing situation. I've outlined some of the main ones below. Some, like the covered screw hole I've tweaked the design for but other's like the XT-60 heater connectors haven't been done as they require an entire board redesign, maybe at a later time....
 
#### Some of the smaller problems I've managed to fix:
1. One of the orange fire accent pieces crossed over a screw hole, that just needed altering in CAD.
2. There is no support in the middle between the two sides, this makes the lid sit awkwardly and not flush, and it doesn't feel robust enough. I modelled a quick bracket that crosses between the two sides, which should in theory fix the problem and is included in the CAD file.
3. The PCB also has no connections for the thermistor, I added these later on manually by soldering straight to the unused GPIO pins of the RP2040 Zero board.
4. The little bars that held in the silica gel pouches kept breaking due to how small they were. I printed an alternative more solid piece to glue in place which are now included in the main CAD file.
5. The I2C pins have also been moved from GPIO 0/1 to the second channel GPIO 2/3 manually with jumper wires, I think GPIO pin 0 may have been faulty as none of the devices worked on that channel but they worked just fine on the other channel and I wasn't reading and GPIO output on pin 0 either. This is probably just a random bad board.

#### Several other bigger problems...
1. The connections to the GND pin of the display and the heater wires were very hard to solder on to the PCB due to the large copper area. That togethor with the lack of use of connectors for other wires made it really hard to troubleshoot/solder properly in the little space there was. So in future I would very definetly use JST connectors for the smaller wires and larger XT60 connectors for the heater wires.

2. The very large PETG pieces were designed to take up all the space on most common printer bed plates to make printing and assembly easier, being 200x200mm. However, this made them very wide and very flat, causing LOTS of warping which in turn actually made a clean assembly very difficult. A fix for this would be making the pieces smaller and devising a different, better way to attach them togethor. Best idea would be printing the pieces vertically, and so reducing warping on the thinner axis of the piece, and the reduced layer adhesion could then be made up for by alternating the smaller pieces so the layer lines don't line up.

3. Spools are hard to replace. This might seem like a very stupid issue for a filament dryer but sadly due to the weight of 1kg spools and the tight spacing it's hard to add or remove them. This is because to replace a spool you need to remove the expanding spool holder system; this in itself can be difficult due to the tolerances needed for it to fit snuggly in place. And then the spool is heavy and has to be extracted from the tight entrance. This togethor with flimsy thin sides makes it quite difficult to remove them easily. Like the others, this requires redesigning the entire system and is not worth it.

4. This isn't neccessiraly an issue but rather an improvement, instead of having one single unit that holds two spools, as is takes up more space than needed, lots of space can be saved by compressing the unit down to just 1 spool and economising on space. A smaller unit would also be easier to print, assemble and test as there would be less complexity involved and less waste if things go wrong. And to make up for the reduction in filament spool capacity, the units could be made modular, to share the same power supply, and automatically connect togethor. 

#### Overcomplicated filament spool holder:
Another not issue, but rather inconvenience is how overcomplicated the spool holder is. It works and does it's job but is very likely to break, in fact it's the piece that would probably break first. Assembly of that piece in particular is also very difficult, both the large amounts of supergluing required for all the small pieces and lining up of the gear racks and spur gear when putting togethor the moving pieces, accidentally turning the spur gear too far, or losing the limiter piece will just make all the gear racks fall out, which is very stresfull. So in future I would use a more simpler mechanism to reduce the complexity.

#### Insulation:
I also really overlooked insulation... The two "left" and "right" pieces scrwe togethor very flush with the heated inserts so there is no risk of escaping air there, however there are large gaps inbetween the door and the two side pieces. This means that any heated air will likely just rise to the top and escape. Adding the cross beams to right the pieces and reduce the gap does help slightly but it's still not properly air sealed. However, besides that gap, the rest of the unit is sealed to a satisfying degree so that air won't escape too easilly.

Even so, if I do redesign the unit in future with the "1 spool modular" idea I would use the latching lock mechanisms on airtight food containers and posssibly even add a space in the walls to add insulation, however the space inbetween the infill should already provide pretty good insultation.

<br clear="all">






## Make your own!

Ask AI how to build a specification section.

Power: 90W minimum, the heater and the PCB traces/MOSFETS are designed to comfortably run within those limits. So check the MOSFET specifications you are using if you want to modify power usage by changing the heaters.

Voltage: The system is designed to run on my laptop charger, which supplies 19V, however as long as the 5V regulator and MOSFETS can run on the specified voltage, it could run higher. I also used 24V fans as that's closest to 19V. However BEWARE that running a higher voltage means you will have to modify the heater design AND check the traces/power specifications so the system can run the new power profile.

### Bill of materials:



- The actual print (alot, probably like 1-2kg+)
- The main PCB (check KiCad files for all the components and external modules)
- 3 5020 fans
- A stepper motor
- Some lasercut acrylic
- MX keycaps (3)
- Some M2 heated inserts and bolts to hold the whole thing togethor

### Printing:
### Electronics & Wiring:
### Assembly:


## Gallery
