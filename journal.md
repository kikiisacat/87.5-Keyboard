---
title: "The 87.5% Keyboard"
github: "https://github.com/kikiisacat/87.5-Keyboard"
description: "A 85% Keyboard, except it has a number pad like a 90% one. The FN keys have been removed (Like a 60% keyboard)  to save space, and are replaced with holding FN + 1,2,3,4,5,6,7,8,9,0,-,= to get FN 1-12.\nI decided to build this keyboard, as it is compact for my workspace, looks cleaner than a 90% keyboard, and has all keys I need and all keys I don't need removed or remapped."
created_at: "2026-10-20"
total_time: "24h 24m"
---

# October 20, 2026: Planning and Parts Finding
<!-- fabricate:entry 773 -->

I finished the keyboard layout in keyboard layout editor, where I discovered I had an extra key for `/~ and also period on the keypad. I also added a FN key and dedicated FN lock from another extra key. The top row of numbers will need to share four modifier keys in firmware.

Parts list:
Raspberry Pi Pico
Gateron G Pro switches
1N4148 diodes
2-layer PCB
MX keycaps
Screws/heatset inserts
LEDs and resistors

https://www.keyboard-layout-editor.com/#/gists/5186175b9df5e2921d1e584f7e60c8e6

![](https://fabricate.hackclub-assets.com/abedb2a76a35715dbbfc63932f288aa27f5d4945663a3e71d6aaca096674fcd7/image-png/Screenshot%202026-10-20%20at%204.47.11%E2%80%AFPM.png)

**Total time spent: 2h**

# October 20, 2026 (entry 2): Finished Schematic
<!-- fabricate:entry 779 -->

I wired up the Raspberry Pi Nano, 78 switches, and the three status LEDs for FN lock, Caps Lock, and Macro Lock.

During the schematic creation process, I also swapped the escape key for a dial that can be used for volume control that can also be pressed down for escape.

![](https://fabricate.hackclub-assets.com/e7b1d3a1c1b26c0b87de32af17286365124901329ad9c857f5323c5aaa47be94/image-png/image.png)

**Total time spent: 3h 30m**

# October 22, 2026: Finished PCB
<!-- fabricate:entry 1101 -->

I arranged all the footprints into the keyboard's shape and wired up all the keys, LEDs, and other components to the pi. I also added keycaps, switches, and the pi to the 3D layout.
The pi will sit on headers connected to the PCB to give clearance to the back mounted resistors under it.

![](https://fabricate.hackclub-assets.com/bd6ac39612680c8f69316b76d1d43df63f8dc9a03b01d6e3352bf967afa36092/image-png/image.png)
![](https://fabricate.hackclub-assets.com/735184d692e263f59a9ec32a09b3dd0b23a82c6bbf505b144562fadbd171e7aa/image-png/image.png)
![](https://fabricate.hackclub-assets.com/d404993fd6d57075bf129c4e215d78c4f887adbe587ffecd4331ad5939f9b50e/image-png/image.png)

**Total time spent: 7h**

# October 24, 2026: Finished Keyboard Case
<!-- fabricate:entry 1186 -->

Imported 3D model into Fusion360 and finished modeling the case around the KiCAD 3D model.
It was pretty straightfowards to make. However, its 23mm tall which might cause hand fatigue while being used, and it was either increased height or increased keyboard length to accomidate for the raspberry pi pico. The RP Pico can probably be moved closer to the PCB to reduce height in real life.


![](https://fabricate.hackclub-assets.com/79b0b32347509cdd652443e38197e853ed22afcde2e032d9cd06023a662b156f/image-png/image.png)
![](https://fabricate.hackclub-assets.com/34e106deb156ca01a68ccdff9070ca395c521b8935fe67ee7d2e6d6273f6e6f2/image-png/image.png)
![](https://fabricate.hackclub-assets.com/f6955bd2dafb38647dfc9834da81eeca04d352972eb62844abec6d00ca0e3638/image-png/image.png)

**Total time spent: 1h**

# October 24, 2026 (entry 2): Finished up Firmware
<!-- fabricate:entry 1218 -->

I finished the firmware using RMK. It has all 78 keys and supports the 24 macro keys, as well as caps lock/fn lock/macro lock handling. The keyboard should be finished now.

![](https://fabricate.hackclub-assets.com/96132fdf787404166abd62ad3e350fb4bd8bd9fc832b8091838b12676d5f8387/image-png/image.png)

**Total time spent: 2h**

# October 29, 2026: The Changes
<!-- fabricate:entry 1555 -->

I believe that an all-gray case still looks the best and that it isn't worth sacrificing the color just to make the case less basic. Instead, I added rounded corners, a switch plate, and give it a 5-degree tilt to make it easier to type.

Everything has been turned into a component and merged with other parts they belong to instead of being seperated.

Also all the keycaps I used were from https://github.com/anhthang/dsa-keycap, and the custom ones that are more than 1x1 were made by taking a 1x1 keycap, splitting it in half, and extruding it to match the new length.

25-dollar grant is because I have most of the parts at home besides the switches and dials, and the PCB is being bought out of pocket to save on shipping costs since its arriving with my other ones.

![](https://fabricate.hackclub-assets.com/2d724b3dd9a55d84fe23fe24cddb7bd0d68c32d29a2c788657d84cbef2947681/image-png/image.png)

**Total time spent: 1h 30m**

# November 3, 2026: Updated the Files
<!-- fabricate:entry 2116 -->

Last revision, I forgot to upload any of the CAD files before resubmitting. I put them back in the github this time and the project should be good to go now.

![](https://fabricate.hackclub-assets.com/7c2fbc98acfdeca7ca508346af189f9b158fbe38adb238272bac5547c3921659/image-png/image.png)
![](https://fabricate.hackclub-assets.com/058456cf3d51b6070bc627ebdcc889c9b5683e5f281487187caf0337525793b0/image-png/image.png)

**Total time spent: 12m**

# November 3, 2026 (entry 2): Updated the Files
<!-- fabricate:entry 2132 -->

I added the M3 heatset insert holes in this revision. I have 4mm, 5mm, and 6mm height inserts, but in the fusion I made the height 5mm. The radius is 3.9mm.

I discovered shipping from the previous switch supplier was 24 dollars and more than the switches themselves so now I'm sourcing them from amazon. Also I switched to the brown tactile switches instead of the yellow linear ones since they have a better "press texture."

![](https://fabricate.hackclub-assets.com/67774d0a0d07a265be9397e843069f48c29470641676a56e501ea7966a43b35e/image-png/image.png)

![](https://fabricate.hackclub-assets.com/285e3c7da391a9a97f4294777617e6e308af9db3005ebc66b19dc5da1862ca53/image-png/image.png)

**Total time spent: 12m**

# December 11, 2026: The Build Process
<!-- fabricate:entry 5976 -->

I started out the build by searching for the resistors, capacitors, diodes, and other parts in my Mouser order. I prepared all the parts, and this time I applied what I learned from the macropad and did some thinking ahead before soldering the parts in order. I used 60/40 solder and discovered that setting the iron to 340 degrees allowed the diodes to be soldered in a lot easier and faster than at 320 degrees during the macropad.

I started by hand soldering the SMD parts like the LEDs, capacitors, and resistors. I then installed 78 diodes and made sure to match their black stripe to the square pad, and when the solder set I trimmed the protruding diode legs. However, I discovered I managed to install a LED the wrong way, because the cut corner faced the wrong direction. Because of this, I had to desolder it with only a soldering iron which was pretty difficult and it also resulted in a GND pad being lifted up. I had to use a multimeter to confirm that the damaged pad was truely broken, and then I was forced to use an insulated wire to connect the GND contact of the broken pad LED to the gnd of the working one.

![](https://fabricate.hackclub-assets.com/b5b1d997e1c461bd8ad3796ab836c8e035e7dbe9070cc3921815289ec550d3dd/image-jpeg/IMG_5012.jpeg)

Afterwards, I realized that I ordered a Pico with Headers, and if I soldered the Pico before the switches, the two switches under the Pico could not connect properly, and if I soldered the switches before the pico the switchplate would block the pico's headers which wouldn't allow them to be soldered. The only solution I could think of is to solder the headers in first, then switches, and then the Pico onto the headers, but to do that I needed to get rid of the current Pico's headers first. I tried to desolder the Pico H's 40 GPIO pins, which caused me to destroy 11 pads during the process including 8 GPIO connections. I decided to get rid of destroyed Pico instead of fixing and and picked up a no-header one. This allowed me to install the headers first, then switches and switch plate, and then solder the pico onto the headers last. I then 3D printed the case and custom keycaps. The keycaps lettering was really small and printing with a 0.2mm nozzle took too long, so I decided to make all the common keys blank with 0.4 and the macro keys the only ones with lettering, as well as the arrows and special keys like "Backspace" and "Enter". The 0.4mm nozzle keycaps were too tight so I had to expand the holes with a + shaped screwdriver. Lastly, I installed the rotary encoder.

![](https://fabricate.hackclub-assets.com/746b67d1eceda3a5ce9953c5b4c538633c13265749502a586864c108ecee49f1/image-jpeg/IMG_5043.jpeg)

Afterwards, I installed the firmware and tested everything. For some reason an entire column was not registering, and when I realized they shared GP12, I had to go back and resolder it, which allowed it to work.

![](https://fabricate.hackclub-assets.com/bffdb1cbc305a3cb6c39080d8d442a56bbf48614f174dd2b5281439969a8b4f4/image-jpeg/IMG_5044.jpeg)

In the end, all switches, the rotary encoder and its button, and all three RGB indicators worked.

I learned that just because everything fits in CAD doesn't mean that it will work in real life, since placements in real life depend on soldering iron and other tools' reach, and that desoldering a lot of through hole connectors such as the RP pico headers takes ten times longer than assembling them in the first place, and can be easy to rip pads. I also discovered that multimeters are more useful than I thought for finding PCB problems and a single bad solder joint can disable a whole feature. Next time, I'm making sure to have an assembly plan so all parts are possible to put together.

**Total time spent: 7h**
