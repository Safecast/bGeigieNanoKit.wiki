<a name="top"></a>
##  bGeigie Nano Assembly Manual v.7.0 (revised August 2018)
**For main board version 1.1r5a**

<p align="center">
<img width="90%" src="https://raw.githubusercontent.com/Safecast/bGeigieNanoKit/master/nano%20manual%20named%20pics/manual%20update%20Aug%202018%20small%20JPEG%20selects/064-NanoUpright1000px.jpg">
</p>

# Table of Contents
F: [FRONT MATERIAL](#front-material)
>F1. [Introduction](#introduction)  
>F2. [Changes since last version](#changes-since-last-version)  
>F3. [Before You Start](#before-you-start)  
>>F3.1. [Warnings](#warnings)  
>>F3.2. [Tools You'll Need](#tools-youll-need)  
>
>F4. [Sort and Check Parts](#sort-and-check-parts) 
 
&nbsp;  
1.&nbsp;[Main Board (PCB)](#main-board-pcb)
>1.1. [Small Components](#small-components)  
>>1.1.1. [Resistors](#resistors)  
>>1.1.2. [Other small components](#other-small-components)  
>>1.1.3. [Switches](#switches)  
>>1.1.4. [Piezo buzzer](#piezo-buzzer)  
>>1.1.5. [iRover Connector (aka Triple Connector)](#irover-connector)  
>  
>1.2. [Daughter boards](#daughter-boards)  
>>1.2.1. [Open Log](#open-log)  
>>1.2.2. [Arduino FIO](#arduino-fio)  
>>1.2.3. [GPS module](#gps-module)  
>>1.2.4. [Display module](#display-module)
>  
>1.3. [Power On Test](#power-on-test)  
>1.4. [Front Plate](#front-plate)  
>1.5. [Battery](#battery)  

&nbsp;  
2.&nbsp;[MIDDLE PLATE](#middle-plate)
>2.1. [iRover](#irover)  
>2.2. [Sensor](#sensor)  
>>2.2.1 [Sensor Screen Attachment](#sensor-screen-attachment)  
>   
>2.3. [Bottom Plate](#bottom-plate)  

&nbsp;    
3.&nbsp;[Pelican Case](#pelican-case)  
&nbsp;  

4.&nbsp;[Additional Tests](#additional-tests)  
>4.1. [Counter Function](#counter-function)  
>4.2. [SD Card](#sd-card)  
>4.3. [GPS Lock](#gps-lock)  
>4.4. [Battery](#battery)  

&nbsp;  
5.&nbsp;[Mounting](#mounting)  
&nbsp;  
6.&nbsp;[Notes](#notes)  

----- 

<a name="front-material"></a>
# F: FRONT MATERIAL 

<a name="introduction"></a>
## F1 Introduction

This manual provides instructions for assembling the [Safecast bGeigie Nano Mobile Radiation Monitoring Device](http://blog.safecast.org/bgeigie-nano/). We're happy to be able to provide this high-performance Geiger counter with GPS logging and memory, which has been developed and field-tested by hundreds of Safecast volunteers and has revolutionized citizen-science-based radiation surveys. 

The kit is an excellent tool for DIY learning. Assembly can take as little as 3-4 hours, depending on your level of skill and experience with electronics. Beginners should allow approximately eight hours.  

For Nano Support: catch-all landing page [[http://nano.safecast.org/]]; these community-edited [[nano wiki pages|https://github.com/Safecast/bGeigieNanoKit/wiki/_pages]]; the links on the home page of Safecast website http://blog.safecast.org/;  the [[Safecast Devices Discussions and Support group|https://groups.google.com/forum/?hl=en#!forum/safecast-devices]]. Contact info@safecast.org. 

You can purchase a bGeigie nano kit at [kithub.cc](https://shop.kithub.cc/products/safecast-bgeigie-nano).


<a name="changes-since-last-version"></a>
## F2 Changes since last version 
This version of the manual reflects changes appropriate for Nano main board version 1.1r5a. The version number of the board is printed on the reverse side. 

<p align="center">
<img width="500" height="750" src="https://github.com/Safecast/bGeigieNanoKit/blob/master/nano%20manual%20named%20pics/manual%20update%20Aug%202018%20small%20JPEG%20selects/000-MainBoardReverseAnnotated1000px%5Bnew%5D.jpg">
</p>
<p align="center">
Caption: Main Board (PCB) reverse side with board version number highlighted.
</p>

Overall, the assembly process is very similar previous versions, but the order of some assembly steps has been changed based on experience teaching the build. In addition, attention is called to components which may be slightly different than those in the original bGeigie nano kit.

![](https://raw.github.com/safecast/bGeigieNanoKit/0fe74739db57eaff2645784c28dcb78e88a4b2f0/nano%20manual%20named%20pics/Pieter_frustrated.jpg)

<a name="before-you-start"></a>
### Before You Start: 
Note that the LND_7317 pancake sensor is very delicate. It has a thin mica covering on one face, inside of which there is a partial vacuum. The mica is easily punctured. Should this occur, it will damage the tube irreparably. We recommend that you leave the pancake sensor in the box until you're ready to attach it. 

IMPORTANT: Some bGeigie Nano kits are provided with a protective mesh screen already attached. Check the sensor in your kit now before you begin building. If the protective mesh screen has not yet been attached, please complete [section 2.2.1 Sensor Screen Attachment](#sensor-screen-attachment) below before continuing.

As with any project, take the time to prepare by gathering the necessary tools, clearing space, reading the manual, and turning off distractions before you start.
 
<a name="warnings"></a>
## F3.1 Warnings 
- The temperature of the soldering iron should be about 200-350 degrees Celsius (400-650 degrees Fahrenheit). 
- Smoke from solder is dangerous for your health, so work in a well-ventilated area. 
- Wear safety glasses when cutting off leads. 
- Do not puncture the Li-Po battery. 
- Be gentle with the kit. Some of the components are fragile. For example, it's possible to inadvertently break the wire leads from the battery. 
<a name="tools-youll-need"></a>
## F3.2 Tools You'll Need 
* Soldering iron or gun
* Solder (60/40)
* Screwdriver (small Phillips-head/plus)
* Needle-nosed pliers
* Nippers (for cutting component leads)

The following may be necessary for addition:
*Clear acrylic nail polish (aka "nail top coat," without glitter) — To use as adhesive for attaching the protective screen to the sensor if necessary (see step  [2.2.1 Sensor Screen Attachment](#sensor-screen-attachment))

___

[[https://raw.github.com/Safecast/bGeigieNanoKit/master/nano%20manual%20named%20pics/assembly.jpg]]

<a name="sort-and-check-parts"></a>
## F4 Sort and Check Parts  

The parts come in several smaller bags. 

— Identify, count, and check the parts against the Parts List wiki page at [https://github.com/Safecast/bGeigieNanoKit/wiki/Parts-List](https://github.com/Safecast/bGeigieNanoKit/wiki/Parts-List)
— You can also check them against the placement diagrams in this manual and relevant photos.
— If parts are missing or damaged, please contact us at info@safecast.org.[link]
— Carefully open the sensor box and check to see if the protective screen is attached. If not, go to [2.2.1 Sensor Screen Attachment](#sensor-screen-attachment).

***  
***

<a name="main-board-pcb"></a>
# 1 Main Board (PCB) 
<p align="center">
<img width="500" height="750" src="https://github.com/Safecast/bGeigieNanoKit/blob/master/nano%20manual%20named%20pics/manual%20update%20Aug%202018%20small%20JPEG%20selects/001-MainBoardFront1000px%5Bnew%5D.jpg">
</p>  
<p align="center">
Caption: Main board (PCP) version 1.1r.5a, front side.
</p
Nearly all of the components attach to the main board (PCB). Consult the Large Parts, Small Parts, and Back Parts placement diagrams below for help with placing parts.

While we suggest starting with the components that lie close to the board before the taller ones, the order of assembly is partly a matter of preference. Similarly, some builders place all of the components first and then solder them, while others prefer to place and solder one component at a time.

Start by attaching four black plastic standoffs to the main board. Insert them into the holes in the corners. 
1. At each corner, insert a 10mm standoff from the upper face of the board. 
2. Attach the corresponding 8mm standoff to each 10mm standoff from the bottom.

***

<a name="small-components"></a>
## 1.1 Small Components 

<a href="https://raw.githubusercontent.com/Safecast/bGeigieNanoKit/master/nano%20manual%20named%20pics/manual%20update%20Aug%202018%20small%20JPEG%20selects/1.1r5x_smallcomponentsV01.jpg" target="_blank">
<p align="center">
<img width="1300" height="550" href="" src="https://github.com/Safecast/bGeigieNanoKit/blob/master/nano%20manual%20named%20pics/manual%20update%20Aug%202018%20small%20JPEG%20selects/1.1r5x_smallcomponentsV01.jpg">  
</p>
</a>
<p align="center">
Click to enlarge Image in a new window
</p>
&nbsp;  
All of the small components go on the main board. Place and solder them, nipping off the leads. Refer to the Small Parts Placement Guide for help with placing these components. You can secure most components in place before soldering them by bending the leads slightly outward; this will allow you to turn the PCB over to solder without the parts falling out. All leads must be closely trimmed so that they project less than 1mm from the surface of the main board.
<p float="left" align="center">
  <img src="https://github.com/Safecast/bGeigieNanoKit/blob/master/nano%20manual%20named%20pics/manual%20update%20Aug%202018%20small%20JPEG%20selects/003-BentLeads%20copy1000px.jpg" width="700" />
  <img src="https://github.com/Safecast/bGeigieNanoKit/blob/master/nano%20manual%20named%20pics/manual%20update%20Aug%202018%20small%20JPEG%20selects/004-NippedLeads1000pxAnnotated.jpg" width="700" />
</p>

<p align="center">
<b>Top</b>: Component leads bent for ease of soldering; <b>Bottom</b>: Component leads properly nipped to less than 1mm height.
</p>  
&nbsp;  

####POLARITY NOTE:
What is polarity and why should you care? Several types of electronic components are designed to work with the current ﬂowing in one direction only, while others can work either way. Putting a component that has polarity in the wrong way will usually just prevent the device from working properly, but in some circumstances it could fry a few things as well. So make sure your components are oriented correctly! 

<a name="resistors"></a>
### 1.1.1 Resistors 

The kit contains 11 resistors (of six values, numbered R1-R10, R12), as listed in the Small Parts Placement Guide. Resistors have no polarity so either side can go in either orientation.

Pay close attention to the color ID stripes as listed on the placement guide. (Be especially careful not to confuse the 4.7k resistor, which has a red stripe, with the 47k one, which has an orange stripe).

Double-check for correct placement against the diagram before you solder. If in doubt, the resistors can be measured with an ohm meter. Ask for help if you need it.

<p align="center">
<img width="500" height="750" src="https://github.com/Safecast/bGeigieNanoKit/blob/master/nano%20manual%20named%20pics/manual%20update%20Aug%202018%20small%20JPEG%20selects/008-PCB-ResistorsIn1000px.jpg">
</p>
<p align="center">
Caption: Main Board (PCB) with all resistors installed
</p>
&nbsp;  

### 1.1.2 Other small components <a name="other-small-components"></a>

<p align="center">
<img  src="https://github.com/Safecast/bGeigieNanoKit/blob/master/nano%20manual%20named%20pics/manual%20update%20Aug%202018%20small%20JPEG%20selects/006-SmallComponents011000px.jpg">  
</p>
<p align="center">
Caption: Small components: diode, capacitors, LEDs, transistor  
</p>
&nbsp;  

### 1.1.2a Diode (D1)
The diode has polarity, so be careful to orient it correctly. The black stripe on one end of the small orange glass part should align with the small white stripe on the component's outline on the board.

### 1.1.2b Capacitors (C1- C3)
While the capacitors in the photo are blue, the ones in your kit may be another color. They have two leads. These capacitors have no polarity and can be inserted in either orientation. Avoid bending the leads too far outward, which can split the capacitors in two.

### 1.1.2c LEDs ("COUNT"; "LOG/ALARM")
There are two LEDs, one blue (for "COUNT") and one red (for "LOG/ALARM"). The "case" or “bulb” of  LEDs may be colored or may be clear. As of this writing, most Nano kits are supplied with clear LEDs, with the red one marked in red with a marker pen. You can also try powering the LEDs up with a 3V battery to check.

<p align="center">
<img width="60%" src="https://github.com/Safecast/bGeigieNanoKit/blob/master/nano%20manual%20named%20pics/manual%20update%20Aug%202018%20small%20JPEG%20selects/010-LED-RedBlue1000pxAnnotated.jpg">  
</p>
<p align="center">
Caption: The LED on the right is red, the one on the left is blue. The LEDs included in your kit may be slightly different so check them before installing.
</p> 
&nbsp;  

LEDs have polarity and must be oriented the proper way. One lead is longer than the other. This longer lead is the positive (+) lead, which goes in the hole marked "+" on the board. The side of the plastic case that's ﬂattened is the negative (-) side. Take care not to overheat the LEDs when soldering. Placing a part that has polarity the wrong way is the most common mistake.

— Place the blue LED in the “COUNT” spot and solder in place.  
— Place the red LED in the “LOG/ALARM” spot and solder in place.  
Note: The LEDs will be more visible if they are installed so they sit about 5mm higher than the main board surface.  

<p align="center">
<img width="75%" src="https://github.com/Safecast/bGeigieNanoKit/blob/master/nano%20manual%20named%20pics/manual%20update%20Aug%202018%20small%20JPEG%20selects/011-LEDsInstalled1000pxAnnotated.jpg">
</p>
<p align="center">
Caption: LEDs properly installed
</p>
&nbsp;  

### 1.1.2d Transistor (T1)

Place the transistor in the "T1" spot. It has three leads, which may need to be spread slightly in order to ﬁt. Mount the transistor so that its shape matches the corresponding “D” shape on the board, with the ﬂat side of the case aligned with the ﬂat side of the diagram.

<p align="center">
<img width="75%" src="https://github.com/Safecast/bGeigieNanoKit/blob/master/nano%20manual%20named%20pics/manual%20update%20Aug%202018%20small%20JPEG%20selects/013-TransistorInstalled1000pxAnnotated.jpg">
</p>
<p align="center">
Caption: Proper orientation for the transistor  
</p>
&nbsp;  

<a name="switches"></a>
## 1.1.3 Switches 

<p align="center">
<img width="95%" src="https://github.com/Safecast/bGeigieNanoKit/blob/master/nano%20manual%20named%20pics/manual%20update%20Aug%202018%20small%20JPEG%20selects/005-SmallComponents02b1000px.jpg">
</p>
&nbsp;  

There are four switches.

### 1.1.3a Dual DIP Switch (SW1) 
The dual DIP switch dims the alarm indicators (i.e., turns the lights and sounds on or off; #1: Speaker "clicks" and small Blue LED “Count” blinks; #2: small Red LED “Log/Alarm”). [edit this?]

— Place the switch in the "SW1" spot. It has four pins. Position the switch with the side labeled "ON" toward the top of the board, aligned under the "SW1" label on the board. The switch must be oriented correctly in order for it to work. 
— Solder the switch in place.

### 1.1.3b Toggle Switch (S3)
The toggle switch alternates between bGeigie and xGeigie modes. The mode is indicated on the transparent top plate, with positions for "bq/m^2 uS/h" and "log cpm".

— Place the toggle switch above the rectangular outline between transistor "T1" and the blue "COUNT" LED. It has three leads, and a mounting clip with two pins. 
— Solder them all in place.

### 1.1.3c Power Switch (S1) 
This is the power switch. 0 = "off," and 1 = "on."

— Place the power switch in spot "S1." The three leads go in the three center holes in the board, the thick mounting pins go in the outer holes.
— Solder them all in place.

### 1.1.3d Push Button Switch (Fn)
The function of the push button switch is user assignable, optional, and not currently implemented. If you would like, you can write code to give it a custom function.

NOTE: The push button switch provided with your kit may be one of several different types. Some have four leads, others have two. Switches that have four legs can easily fit in a vertical orientation (switch facing up). With switches that have two long leads, it's helpful to bend the switch over for clearance, inserted into the two holes away from the board edge. Those that have two short leads also should be inserted into the two holes away from the board edge. 

<p align="center">
<img width="90%" src="https://github.com/Safecast/bGeigieNanoKit/blob/master/nano%20manual%20named%20pics/manual%20update%20Aug%202018%20small%20JPEG%20selects/007-PushSwitches1000px.jpg">
</p>
<p align="center">
Caption: Your kit may include one of these three types of push button switches, or another type.
</p>
&nbsp;  
&nbsp;  

<p align="center">
<img width="90%" src="https://github.com/Safecast/bGeigieNanoKit/blob/master/nano%20manual%20named%20pics/manual%20update%20Aug%202018%20small%20JPEG%20selects/009-2pinPushSwitch1000pxAnnotated.jpg">
</p>
<p align="center">
Caption: Proper orientation of a two-pin push button switch
</p>
&nbsp;  

— Place the push button switch in the "Fn" spot and solder in place.

### 1.1.4 Piezo Buzzer <a name="piezo-buzzer"></a>
The buzzer goes in the large circular spot in the upper left quadrant of the main board, and has two leads. It can go in any orientation. There are extra holes in the board to accommodate buzzers of different sizes. The buzzer should fit flat.  

— Insert the leads of the buzzer in the appropriately sized holes and solder in place.

<p align="center">
<img width="75%" src="https://github.com/Safecast/bGeigieNanoKit/blob/master/nano%20manual%20named%20pics/manual%20update%20Aug%202018%20small%20JPEG%20selects/012-BuzzerHoles1000pxAnnotated.jpg">
</p>
<p align="center">
Caption: Mounting holes for piezo buzzer.
</p>
&nbsp;  
&nbsp;  

<p align="center">
<img width="75%" src="https://github.com/Safecast/bGeigieNanoKit/blob/master/nano%20manual%20named%20pics/manual%20update%20Aug%202018%20small%20JPEG%20selects/014-BuzzerHolder1000px.jpg">
</p>
<p align="center"> 
Caption: The piezo buzzer may be attached to a cardboard holder. It’s easiest to just snip it off close to the cardboard.
</p>
&nbsp;  

<a name="irover-connector"></a>
## 1.1.5 iRover Connector 

The iRover connector is installed on the rear side of the main board. It connects a three-wire lead from the iRover (the sensor controller and high voltage supply board) to the main board. The kit comes with a 10-pin length, angled male header; cut a 3-pin length from this to use as the iRover connector (more info about the headers that are provided can be found in [section 1.2 Daughter Boards](#daughter-boards) below).  

[Editors note: add photo of cutting 3pin length]  

Temporarily attach the plug of the three-wire lead to a 3-pin angled header. This will help maintain the proper angle of the header and make it easier to handle. The three-pin angled header must be inserted from the rear side of the main board in the position labeled with a diagram and “+p-” and can be soldered from either side of the board. It might be easier to solder it in place on the rear side first, before flipping the board over, for ease of handling. Note that the iRover connector must be attached before attaching the OpenLog, which fits near it on the front side of the main board.

<p align="center">
<img width="90%" src="https://github.com/Safecast/bGeigieNanoKit/blob/master/nano%20manual%20named%20pics/manual%20update%20Aug%202018%20small%20JPEG%20selects/015-TripleConnectorHoles1000pxAnnotated.jpg">  
</p>
<p align="center">
Caption: The iRover Connector is installed on the back of the board in the position indicated by this diagram.
</p>
&nbsp;  
&nbsp;  

<p align="center">
<img width="90%" src="https://github.com/Safecast/bGeigieNanoKit/blob/master/nano%20manual%20named%20pics/manual%20update%20Aug%202018%20small%20JPEG%20selects/016-TripleConnectorWithLead1000pxAnnotated.jpg">  
</p>
<p align="center">
Caption: The three-wire lead temporarily attached to a 3-pin angled header for ease of positioning.
</p>
&nbsp;  
&nbsp;  

<p align="center"> 
<img width="90%" src="https://github.com/Safecast/bGeigieNanoKit/blob/master/nano%20manual%20named%20pics/manual%20update%20Aug%202018%20small%20JPEG%20selects/017%20TripleConnectorInPlace1000pxAnnotated.jpg"> 
</p>
<p align="center"> 
Caption: The iRover Connector in place.
</p>
&nbsp;  
&nbsp;  

<p align="center"> 
<img width="90%" src="https://github.com/Safecast/bGeigieNanoKit/blob/master/nano%20manual%20named%20pics/manual%20update%20Aug%202018%20small%20JPEG%20selects/018-TripleConnectorSolder011000pxAnnotated.jpg"> 
</p> 
<p align="center">
Caption: Solder joints for the iRover Connector for ease of handling
</p>
&nbsp;  
&nbsp;  

<p align="center"> 
<img width="90%" src="https://github.com/Safecast/bGeigieNanoKit/blob/master/nano%20manual%20named%20pics/manual%20update%20Aug%202018%20small%20JPEG%20selects/019-TripleConnectorSolder021000pxAnnotated.jpg"> 
</p> 
<p align="center"> 
Caption: Proper solder joints for the iRover Connector.
</p>
&nbsp;  

After you've installed all of the small components, the top of the main board should look like this:

[[https://github.com/Safecast/bGeigieNanoKit/blob/master/nano%20manual%20named%20pics/manual%20update%20Aug%202018%20small%20JPEG%20selects/_020-SmallComponentsIn-1000px%5Bnew%5D.jpg]]  
<p align="center">
Caption:  Front side view of Main Board (PCB) with all small components installed.
</p>

<a href="#top">Back to top of page</a>
***

<a name="daughter-boards"></a>
## 1.2 Daughter Boards 

### Overview:
<a
[[https://github.com/Safecast/bGeigieNanoKit/blob/master/nano%20manual%20named%20pics/manual%20update%20Aug%202018%20small%20JPEG%20selects/v1.0r3_placement%20guide%20large%20parts.jpg]]  
<p align="center">
Caption: Placement guide for daughter boards and headers (Board pictured may be an earlier version but the component placement remains the same).  

</p>
&nbsp;  

The bGeigie Nano uses several daughter boards (sometimes called “breakouts” or “shields”), including  the OpenLog memory unit, the Arduino FIO processor, the GPS module, and the OLED display. These are attached to the main board with headers, which are long black plastic components with metal pins or legs. Headers are provided in three types (male straight, male angled, and female straight) and several lengths. Most of them need to be cut to the needed length. In many cases they can be easily snapped to the right length, but in some cases a cutting tool such as a knife or nippers may be needed. 

Although it is not crucial that the daughter boards be installed in the sequence we describe here, we have found that our method, which begins with those which stand closest to the main board and ends with those highest from it, makes it a bit easier to handle at each stage. The headers for the daughter boards are all mounted from the front side of the main board. They have a “long pin” side and a “short pin” side, and in most cases this orientation is very important. In our method, the long pins of the headers always go into the holes in the board and the short ones project above and are soldered to the breakouts. Please pay close attention to the instructions for each component. To visualize the fit of the parts, study the relevant photos and diagrams and the parts. We have designed the bGeigie Nano and its assembly method so that in most cases the daughter board itself acts as a placement aid. We've found it easier to assemble each daughter board and its headers to the main board first and then solder them. 

It’s easy to mistakenly cut headers to the wrong length, so be careful when cutting them. While it’s possible to cut them all beforehand, we’ve found that it’s less confusing if they’re cut as needed. 

The following headers should be found in the kit: [CHECK!!]

* One 40-pin (or “leg”) length, straight, male header. 

* One 19-pin length, male header. 

* One 10-pin length, angled, male header.

* One 8-pin length, female header: Used uncut for mounting the OLED display.
		

<a name="open-log"></a>
### 1.2.1 OpenLog 

(This writes the data to a micro-SD card) 

* Foam tape is used between the OpenLog and the main board to help secure it and to prevent the microSD card from accidentally being inserted into the space between the logger and the main board. Cut a 5mm x 8mm piece of foam tape and attach it to the metal housing on the underside of the OpenLog.

* Insert a 6-pin length of male header into the 6 holes at the top of the "OPEN LOG" spot on the main board, long pins facing down. Do not solder it yet.

* Peel the backing from the foam tape, align the OpenLog carefully with the header pins, and press it into position. 

* Solder the 6 pins of the header to the OpenLog from above and to the main board from the rear.

![IMG_2295 021-OpenLogSpot](https://github.com/Safecast/bGeigieNanoKit/blob/master/nano%20manual%20named%20pics/manual%20update%20Aug%202018%20small%20JPEG%20selects/021-OpenLogSpot1000pxAnnotated.jpg)  
<p align="center">
Caption: OpenLog location
</p>
&nbsp;  
&nbsp;  

![IMG_2298 022-OpenLog](https://github.com/Safecast/bGeigieNanoKit/blob/master/nano%20manual%20named%20pics/manual%20update%20Aug%202018%20small%20JPEG%20selects/022-OpenLog1000px.jpg)  
<p align="center">
Caption: OpenLog component
</p>
&nbsp;  
&nbsp;  

![IMG_2307 023-OpenLogTape](https://github.com/Safecast/bGeigieNanoKit/blob/master/nano%20manual%20named%20pics/manual%20update%20Aug%202018%20small%20JPEG%20selects/023-OpenLogTape1000px.jpg)  
<p align="center">
Caption: Underside of open log with foam tape attached to metal housing.
</p>
&nbsp;  
&nbsp;  

![IMG_2313 024-OpenLogHeaderIn](https://github.com/Safecast/bGeigieNanoKit/blob/master/nano%20manual%20named%20pics/manual%20update%20Aug%202018%20small%20JPEG%20selects/024-OpenLogHeaderIn1000pxAnnotated.jpg)  
<p align="center">
Caption: 6-pin header inserted long-pins down into main board.
</p>
&nbsp;  
&nbsp;  

[Image: < IMG_2318 025-OpenLogSoldered.jpg>
Caption: Header soldered to OpenLog.		

<a name="arduino-fio"></a>
### 1.2.2 Arduino FIO 

The Arduino Fio is a microcontroller board based on the Atmel AVR ATmega328P microcontroller. This is the programmable brain of the Nano. (Fio is the name of this version of Arduino board. FIO also stands for Funnel Input/Output. For background, see the [[Fio home page|http://arduino.cc/en/Main/ArduinoBoardFio]] on the [[arduino.cc website|http://arduino.cc/]]; also see the [[Sparkfun page|https://www.sparkfun.com/products/10116]] and [[wikipedia table of Arduinos|http://en.wikipedia.org/wiki/List_of_Arduino_boards_and_compatible_systems]].) 

![IMG_2334 026-FIOwAngledHeader](https://github.com/Safecast/bGeigieNanoKit/blob/master/nano%20manual%20named%20pics/manual%20update%20Aug%202018%20small%20JPEG%20selects/026-FIOwAngledHeader1000px.jpg)
<p align="center">
Caption: The Arduino FIO module showing the 7-pin angled header. 
</p>
&nbsp;  

NOTE: The FIO has a small switch on the underside which should be turned OFF before installing it! 

*  A 6-pin length of angled male header goes on the Fio itself, in the row of holes beginning with GNDBLK and ending with DTR GRN. It is inserted from the top in the orientation shown (short pins go into the FIO board) and soldered on the bottom (see photo). This is used to connect the Fio to a computer for programming, such as firmware updates, when necessary. 

![IMG_2333 027-FIOwAngledHeaderIn](https://github.com/Safecast/bGeigieNanoKit/blob/master/nano%20manual%20named%20pics/manual%20update%20Aug%202018%20small%20JPEG%20selects/027-FIOwAngledHeaderIn1000pxAnnotated.jpg)
<p align="center">
Caption: The Arduino FIO module with the 7-pin angled header in place.
</p>
&nbsp;  

NOTE: For the straight headers, it is easiest to place them all without soldering, and then use the FIO itself as an alignment guide to ensure proper positioning. 

*  A 14-pin length of male header goes on the left side of the Fio outline on the main board, holes D13 to 3V3, long pins down.  
*  An 8-pin length of male header goes on the upper right side of the Fio outline, in holes A0 through A7, long pins down. 


* There are four pairs of holes in the main board labeled CHG, BATT, SW, and DTR-CTS. Each gets a 2pin male header, long pins down. It’s easy to forget these, so make sure you install them before you solder the Fio to the board. 

![IMG_2340 028-FIOheadersIn, Add Highlights](https://github.com/Safecast/bGeigieNanoKit/blob/master/nano%20manual%20named%20pics/manual%20update%20Aug%202018%20small%20JPEG%20selects/028-FIOheadersIn1000pxAnnotated.jpg)
<p align="center">
Caption: 14-pin, 8-pin, and 2-pin headers in place
</p>
&nbsp;  

* Carefully place the FIO onto the headers, aligning the pins into the holes as you go. All of the pins need to be soldered on both the bottom of the main board and to the FIO. It’s a bit tricky to turn the assembly over before both sides are soldered and the FIO firmly held in place. We recommend soldering a pair of pins on the FIO side first — the BAT+ and D13 pins — then carefully turning it over and soldering the corresponding pins on the rear side of the main board. A tool handle or other small object can be used to prop the FIO in place while a pair of pins are soldered on the underside of the main board. Once a pair of pins have been soldered on each side, the alignment can be checked and adjusted as necessary. 

![IMG_2342 029-FIOunsoldered, Highlights](https://github.com/Safecast/bGeigieNanoKit/blob/master/nano%20manual%20named%20pics/manual%20update%20Aug%202018%20small%20JPEG%20selects/029-FIOunsolderedAnnotated1000px%5Bnew%5D.jpg)
<p align="center">
Caption: Fio in place, showing location of BAT+ and D13 pins to be soldered first
</p>
&nbsp;  

* Solder the remaining header pins on both sides. 

![IMG_2349 030-FIO soldered](https://github.com/Safecast/bGeigieNanoKit/blob/master/nano%20manual%20named%20pics/manual%20update%20Aug%202018%20small%20JPEG%20selects/030-FIO%20soldered1000px.jpg)
<p align="center">
Caption: FIO soldered to the header pins.
</p>
&nbsp;  

* <b>IMPORTANT</b>: Carefully trim all of the header pins on the underside of the main board to avoid puncturing the battery later!
		
<a name="gps-module"></a>
### 1.2.3 GPS module 

(Global Positioning System receiver, which makes it possible to precisely locate where a reading was taken) 

The GPS module is also mounted mechanically using hardware before soldering it in place, to ensure proper positioning.

![IMG_2352 031- GPSspot](https://github.com/Safecast/bGeigieNanoKit/blob/master/nano%20manual%20named%20pics/manual%20update%20Aug%202018%20small%20JPEG%20selects/031-%20GPSspot1000pxAnnotated.jpg)
<p align="center">
Caption: GPS module location. Note the two large holes for the mounting hardware.
</p>
&nbsp;  

* The GPS unit comes with a metal battery clip. It's not needed, and in fact, can cause problems if it's installed, so it should be discarded.

![IMG_2355 032-GPSwClip](https://github.com/Safecast/bGeigieNanoKit/blob/master/nano%20manual%20named%20pics/manual%20update%20Aug%202018%20small%20JPEG%20selects/032-GPSwClip1000px.jpg)
<p align="center">
Caption: GPS module showing the unused battery clip which may be discarded.
</p>
&nbsp;  

* Two 5mm-long metal standoffs (like long hex nuts) are mounted to the front face of the main board using stainless steel screws inserted from the opposite side. These will help keep the module and the header properly positioned while soldering them.

* A 9-pin length of male header goes into the holes at the top of the "GPS" spot on the main board. In this case the long pins should face upward.

![IMG_2361 033-GPSstandoffsHeader](https://github.com/Safecast/bGeigieNanoKit/blob/master/nano%20manual%20named%20pics/manual%20update%20Aug%202018%20small%20JPEG%20selects/033-GPSstandoffsHeader1000pxAnnotated.jpg)
<p align="center">
Caption: 5mm metal standoffs for mounting the GPS module and 9-pin header in place (note long pins facing upward).
</p>
&nbsp;  

* Align the GPS module to the header pins and attach it to the standoffs using two stainless steel screws inserted from the top. It should be held firmly in a horizontal position, parallel to the main board.

![IMG_2365 035-GPSinstalled](https://github.com/Safecast/bGeigieNanoKit/blob/master/nano%20manual%20named%20pics/manual%20update%20Aug%202018%20small%20JPEG%20selects/035-GPSinstalled1000pxAnnotated.jpg)
<p align="center">
Caption: The GPS module screwed in place.
</p>
&nbsp;  

![IMG_2368 034-GPSside](https://github.com/Safecast/bGeigieNanoKit/blob/master/nano%20manual%20named%20pics/manual%20update%20Aug%202018%20small%20JPEG%20selects/034-GPSside1000pxAnnotated.jpg)
<p align="center">
Caption: The GPS module should be parallel to the main board as shown here.
</p>
&nbsp;  

* Solder the 9 header pins to both the top of the GPS module and to the rear side of the main board. 


<a name="display-module"></a>
### 1.2.4 Display module (OLED) 
			
(Organic Light-Emitting Diode display) There's more than one way to do this, and some variation in hardware provided. This is our currently preferred method. The module is mechanically attached to the main board in the correct position using hardware before any soldering is done: 

![IMG_2354 036-OLEDspot, Highlights](https://github.com/Safecast/bGeigieNanoKit/blob/master/nano%20manual%20named%20pics/manual%20update%20Aug%202018%20small%20JPEG%20selects/036-OLEDspot1000pxAnnotated.jpg)
<p align="center">
Caption: The OLED display module location. Note the two large oval holes for the mounting hardware.
</p>
&nbsp;  

* Attach two 10mm-long metal standoffs at the OLED mounting locations on the main board, using stainless steel screws inserted from the opposite side. The standoffs in your kit may be slightly different from those pictured. 

![Image 37](https://github.com/Safecast/bGeigieNanoKit/blob/master/nano%20manual%20named%20pics/manual%20update%20Aug%202018%20small%20JPEG%20selects/037-OLEDstandoffs1000pxAnnotated.jpg)
<p align="center">
Caption: 10mm metal standoffs in place.
</p>
&nbsp;  

* Insert the long pins of an 8-pin male header into the 8-pin female header. Then insert the female header pins into the main board. Do not solder yet.


Caption: 8-pin male header and 8-pin female header assembled and in place.

* Align the display module with the protruding header pins and the standoffs, and screw in place using two stainless steel screws. Do not tighten the screws yet.

* Solder the female header pins to the main board from the rear side, and the male header pins to the display module from the top. The display will be easily removable. 

![IMG_2404 039-OLEDscrews.](https://github.com/Safecast/bGeigieNanoKit/blob/master/nano%20manual%20named%20pics/manual%20update%20Aug%202018%20small%20JPEG%20selects/039-OLEDscrews1000px.jpg)  

[[https://github.com/Safecast/bGeigieNanoKit/blob/master/nano%20manual%20named%20pics/manual%20update%20Aug%202018%20small%20JPEG%20selects/image%5Bnew%5D.png]]  
<p align="center">
Caption: OLED display module installed, with black plastic portion of the male header in place
</p>
&nbsp; 



The display should be functional at this point, but because there are slight high differences between the headers and the standoffs we prefer to improve the fit as follows. This is optional.

OPTIONAL STEP!

IT MUST BE DONE CAREFULLY TO AVOID BENDING THE HEADER PINS.
IF YOU ARE NOT FULLY CONFIDENT OF YOUR SKILLS DO NOT ATTEMPT IT.
 
This optional step involves removing the black plastic portion of the 8-pin male header attached to the OLED display module. This will allow the OLED display module to seat properly.

* Remove the display and turn it over. The 8-pin male header should have been soldered to the display at this point and remain attached. Using needle-nosed pliers, nippers, or a similar tool carefully pry the black plastic piece away from the display until it is free.

![IMG_2384 040-RemoveDisplayHeader](https://github.com/Safecast/bGeigieNanoKit/blob/master/nano%20manual%20named%20pics/manual%20update%20Aug%202018%20small%20JPEG%20selects/040-RemoveDisplayHeader1000px.jpg)
<p align="center">
Caption: Removing the black plastic portion of the 8-pin male header attached to the OLED display module.
</p>
&nbsp;  

* Reattach the display module using screws as before.

![Image 38](https://github.com/Safecast/bGeigieNanoKit/blob/master/nano%20manual%20named%20pics/manual%20update%20Aug%202018%20small%20JPEG%20selects/038-DisplayHeaderMod1000pxAnnotatedScrews02%5Bnew%5D.jpg)
<p align="center">
Caption: When the black plastic portion of the male header is removed, the assembly will look like this. Note: In this photo the mounting screws have not yet been replaced.
</p>
&nbsp;  

END OF OPTIONAL STEP  

<a href="#top">Back to top of page</a>
***

<a name="power-on-test"></a>
## 1.3 Power On Test 

!! IMPORTANT: Make sure you're running the most recent firmware. You can download it at:
[https://github.com/Safecast/bGeigieNanoKit](https://github.com/Safecast/bGeigieNanoKit)

Once you've ﬁnished assembling the main board, including the daughter boards, it's a good idea to do a power on test. This involves temporarily connecting the battery and turning the unit on. We recommend doing this because it's much easier to ﬁx problems that might be due to misplaced or poorly connected components before the unit is fully assembled. The same test sequence can be used for diagnostics after the entire nano is assembled. 

1. Before connecting the battery: 
* There is a small ON/OFF switch on the underside of the FIO. Make sure that it is in the OFF position. If you didn't remember to do this  before attaching the FIO, it's accessible (barely!) on the assembled unit. If this switch is in the ON position, the unit will power up as soon as the battery is connected, and power switch attached to the main board will not function.  

* Remove the micro-SD card if it has been inserted into the open lock    
* Set the switches on the main board:  
	A. DIP switch: both in ON position  
	B. Toggle switch: Can be in either position, but we suggest moving it to the down position (log/cpm)  
	C. Power switch: in OFF position  

* Plug the battery connector to the FIO. 

* Turn the power switch to ON 

What appears on the display may change with upgrades to the ﬁrmware. With ﬁrmware version 1.4.1, in a moment, the display should show: 

D. The splash screen, with the word SAFECAST.  

E. The welcome screen:  
* Unit version number  
* Unit ID number  
* Battery charge level  
* Mode indicator  
* Alarm setting  
* Customizable text string (useful for putting a name)  

F. The main screen  

G. With the toggle switch in the down position (logging mode/CPM), (during a mid-assembly test, with the sensor not connected)  

Left column:  
* 0 CPM  
* 0 uSv/hr  
* NO SD CARD (when the SD card is installed, this should display Date/time).  
&nbsp;  

Right column:  
* battery charge indicator  
* No GPS (probably, though in certain conditions it may lock quickly and show the number of GPS satellites it's  receiving signals from)  
* XXm (height)  
* XXhXXm (elapsed time) 
&nbsp;  

H. With the toggle switch in the up position (Bqm2/uSv/h), the display should show (see photo below):  

In a single column:  
* 0uSv/hr  
* 0CPM 0Bq/m2, alternating with Mx=0 (max reading since reset)  
* Ds=0 (cumulative dose since reset)  
* NO SD CARD, etc, as above  
  
I. Several LEDs should illuminate.  

J. The red power light should be glowing visibly glow beneath the upper end of the Fio.  

K. A small red LED on the GPS breakout should blink.  

L. A small blue LED on the OpenLog light should blink. 

This completes the basic test (additional tests can be performed after completion ([see section 4 below](#additional-tests)): 

<p align="center">
<img src="https://github.com/Safecast/bGeigieNanoKit/blob/master/nano%20manual%20named%20pics/manual%20update%20Aug%202018%20small%20JPEG%20selects/041-PowerOnSuccess1000px.jpg">
</p>
<p align="center">
Caption: Successful power-on test.  The battery is attached and the main screen is being displayed.
</p>
&nbsp;  

<a href="#top">Back to top of page</a>
***

<a name="front-plate"></a>
## 1.4 Front Plate 

![Image 37](https://github.com/Safecast/bGeigieNanoKit/blob/master/nano%20manual%20named%20pics/manual%20update%20Aug%202018%20small%20JPEG%20selects/077%20three_plates1000pxAnnotated%5Bnew%5D.jpg)
<p align="center">
Caption: Front, back, and middle plates. Remove paper backing before installing.  
</p>
&nbsp;  

There are three laser-cut acrylic plates: front, middle, and back. Now is a good time to attach the front plate, to make it easier to handle the unit during the remaining steps. The front plate has the Safecast logo, the unit serial number, and cutouts for the display, GPS, and FIO. Remove the brown paper backing from the plate and attach it to the black plastic standoffs using four clear acrylic screws. 

![IMG_2415 042-FrontPlate](https://github.com/Safecast/bGeigieNanoKit/blob/master/nano%20manual%20named%20pics/manual%20update%20Aug%202018%20small%20JPEG%20selects/042-FrontPlate1000px.jpg)
<p align="center">
Caption: Front plate attached using four clear acrylic screws 
</p>
&nbsp;  
&nbsp;  

<a href="#top">Back to top of page</a>
***

<a name="battery"></a>
## 1.5 Battery 

![Image 73](https://github.com/Safecast/bGeigieNanoKit/blob/master/nano%20manual%20named%20pics/manual%20update%20Aug%202018%20small%20JPEG%20selects/073%20battery-compo011000px%5Bnew%5D.jpg)
<p align="center">
Caption: Size comparison of 1200mAh (A, top) and 2000mAh (B, bottom) batteries.  
</p>
&nbsp;  

The bGeigie Nano uses a 3.7V Lithium Polymer (Li-Po, Li-Poly) battery. The one included with your kit will probably have either a 1200 or 2000mAh rating. Attention: The battery is encased in a thin mylar membrane. If this is punctured, the battery can be hazardous, and fire can possibly result. Handle it carefully! To guard against this hazard a plastic protective sheet is provided, and foam tape is used to provide a protective buffer space between the battery and the other components.

Charging the new battery full with the first use is recommended. The percentage of battery charge appears in the startup screen and a graphic indicator is displayed in the bottom right during use. The 1200mAh battery will give 24-30 hours of use on a full charge, while the 2000mAh type will give over 40 hours. Recharging is via a cable between the miniUSB port on the bottom of the Fio to a USB on a computer or a correctly rated miniUSB recharger (such as https://www.sparkfun.com/products/10401).   (Do not connect a miniUSB cable from a power-ON USB source without first turning Power OFF on the Nano.) Replace a broken or worn-out battery with one with the same voltage rating. If higher-voltage batteries are used the Nano charge circuit may overheat. 

![IMG_2422 043-Battery](https://github.com/Safecast/bGeigieNanoKit/blob/master/nano%20manual%20named%20pics/manual%20update%20Aug%202018%20small%20JPEG%20selects/043-Battery1000px.jpg)
<p align="center">
Caption: Battery. This one is 1200mAh, Your kit may contain a slightly different type.
</p>
&nbsp;  

This step uses double-sided foam tape which is a bit hard to remove if something goes wrong. It’s best to do a dry run before actually attaching the battery with the foam tape! There is more than one way to attach the battery, but this is our currently preferred method. There is no soldering in this step.


* First tape layer: Cut four pieces of foam tape about 2cm in length, and attach them to the corners of the battery.

* Protective plastic sheet:  In the photo, the protective sheet is pink, but the one in your kit may be clear or another color. Cut it so that it extends about 5mm beyond the battery on all sides. Peel the paper backing from the tape and carefully attach the plastic sheet to the battery.

* Second tape layer: Attach four more pieces of foam tape, about 2cm long, at the corners like before.

![IMG_2431 045-BatteryTapePlastic01](https://github.com/Safecast/bGeigieNanoKit/blob/master/nano%20manual%20named%20pics/manual%20update%20Aug%202018%20small%20JPEG%20selects/045-BatteryTapePlastic011000pxAnnotated.jpg)
<p align="center">
Caption: Steps for attaching foam tape and the plastic battery protector. 
<b>Left</b>: First layer of tape. Four pieces attached at the corners of the battery. 
<b>Center</b>: The plastic battery protector sheet trimmed so it’s larger than the battery by about 5mm on all sides, then attached to the first layer of tape.
<b>Right</b>: Second layer of tape, again four pieces attached at the corners.
</p>
&nbsp;  

* Attaching the battery to the main board: The battery will align with the large white Safecast logo on the rear side of the main board. The battery lead should extend from the bottom, towards the side with the connectors. Peel the paper backing from the tape, carefully position the batter and press it into place.

![IMG_2448 046-BatteryToPCB](https://github.com/Safecast/bGeigieNanoKit/blob/master/nano%20manual%20named%20pics/manual%20update%20Aug%202018%20small%20JPEG%20selects/046-BatteryToPCB1000px.jpg)
<p align="center">
Caption: <b>Left</b>: The battery should be positioned above the Large white Safecast logo on the rear of the main board. The battery lead should extend from the bottom.
<b>Right</b>: Battery in correct position
</p>
&nbsp;  

* When properly installed, there should be about 3mm of space between the battery and the main board, wit the plastic sandwiched in-between. 

![IMG_2455 047-BatterySide, Add Highlight](https://github.com/Safecast/bGeigieNanoKit/blob/master/nano%20manual%20named%20pics/manual%20update%20Aug%202018%20small%20JPEG%20selects/047-BatterySide1000pxAnnotated.jpg)
<p align="center">
Caption: Side view showing the proper space between the main board and the battery, with the plastic protector in-between. This will help ensure that the battery will not be punctured by any remaining sharp leads etc protruding from the rear of the main board.
</p>
&nbsp;  

* The battery lead will be more easily routed to its connector if it is carefully bent in a u-turn fashion.

![IMG_2420 044- BatteryLeadBend](https://github.com/Safecast/bGeigieNanoKit/blob/master/nano%20manual%20named%20pics/manual%20update%20Aug%202018%20small%20JPEG%20selects/044-%20BatteryLeadBend1000pxAnnotated.jpg)
<p align="center">
Caption: The battery lead bend.
</p>
&nbsp;  

* It will be easier to route the battery lead to the connector and avoid it sticking out if it’s given a single-loop twist. Leave the battery disconnected for now, however, to avoid problems during the next assembly steps.

![IMG_2458 048-BatteryLeadTwist](https://github.com/Safecast/bGeigieNanoKit/blob/master/nano%20manual%20named%20pics/manual%20update%20Aug%202018%20small%20JPEG%20selects/048-BatteryLeadTwist1000px.jpg)
<p align="center">
Caption: The battery lead with fit more easily if the lead is given a single-loop twist like this.
</p>
&nbsp;  

<a href="#top">Back to top of page</a>
***
***

<a name="middle-plate"></a>
# 2 MIDDLE PLATE 
	
Overview: Two important components, the iRover power supply and the sensor, are mounted to the middle acrylic plate. As with the other steps, orientation and alignment are crucial. There are only four solder joints to be made, however. 

<a href="#top">Back to top of page</a>
***

<a name="irover"></a>
## 2.1 iRover 

(The iRover is the controller board and HV (high voltage) supply for the pancake sensor) 
The iRover is attached to the middle plate using 5mm-long metal standoffs and screws. Before this can be done, however, the three-wire lead (used as a placement guide for the iRover connector in step [1.1.5 iRover Connector](#irover-connector)) must be soldered to the iRover. Most iRovers currently supplied have three small holes for this connection. Others, however, may have three small pins or metal bumps. We will show the procedure for iRovers with three holes. If the type included in your kit is different, everything other than the solder connections themselves will be the same.

* The “front” of the iRover has a thick red wire sticking out of it. The 3-wire lead will be attached from the opposite (rear) side. Locate the three holes on the rear side.

![image 49, Add Highlights](https://github.com/Safecast/bGeigieNanoKit/blob/master/nano%20manual%20named%20pics/manual%20update%20Aug%202018%20small%20JPEG%20selects/049-iRoverRear1000pxAnnotated.jpg)
<p align="center">
Caption: Rear view of iRover, showing three holes for connecting the three-wire lead. The iRover in your kit may be slightly different
</p>
&nbsp;  

*  Split the ends of the three wires slightly and strip them to leave about 5mm of wire exposed. (The colors of the 3-wire connector included in your kit may be different, but red wire will always be positive). Tin the ends of the wires to make inserting them easier. Insert the stripped ends of the three-wire lead into the holes in the iRover, paying careful attention to the orientation shown in the photo. The red wire should go nearest the closest edge as shown. Solder the wires in place from the opposite side. 
 
![IMG_2462 050-iRover3wiresIn](https://github.com/Safecast/bGeigieNanoKit/blob/master/nano%20manual%20named%20pics/manual%20update%20Aug%202018%20small%20JPEG%20selects/050-iRover3wiresIn1000pxAnnotated.jpg)
<p align="center">
Caption: Placement of the stripped ends of the three-wire lead into the holes in the iRover. The red wire should go nearest the closest edge.
</p>
&nbsp;  

![IMG_2468 051-iRover3wireLeadAttached](https://github.com/Safecast/bGeigieNanoKit/blob/master/nano%20manual%20named%20pics/manual%20update%20Aug%202018%20small%20JPEG%20selects/051-iRover3wireLeadAttached1000px.jpg)
<p align="center">
Caption: The iRover with the 3-wire lead attached.
</p>
&nbsp;  

* Remove the paper backing from the middle plate and orient it as shown in the photo, paying attention to the sensor placement outline. Attach two 5mm stainless steel standoffs to the two small holes near the bottom of the plate (not the corner holes!). Attach them with stainless steel screws inserted from the back of the plate. 

![IMG_2470 052-MiddlePlateStandoffs, add highlight and outline](https://github.com/Safecast/bGeigieNanoKit/blob/master/nano%20manual%20named%20pics/manual%20update%20Aug%202018%20small%20JPEG%20selects/052-MiddlePlateStandoffs1000pxAnnotatedv02.jpg)
<p align="center">
Caption: The middle plate with two 5mm-long metal standoffs attached using screws from the bottom side. Pay careful attention to the orientation relative to the sensor placement outline.
</p>
&nbsp;  

* Position the iRover board on the standoffs, and attach it with two stainless steel screws inserted from the top. Make sure the side of the iRover with the 3-wire lead is on the bottom, and the thick red wire with the black connector on the top face is roughly centerline with the plate.

![IMG_2475 053-MiddlePlateIroverIn](https://github.com/Safecast/bGeigieNanoKit/blob/master/nano%20manual%20named%20pics/manual%20update%20Aug%202018%20small%20JPEG%20selects/053-MiddlePlateIroverIn1000pxAnnotated%5Bnew%5D.jpg)
<p align="center">
Caption: When attaching the iRover to the middle plate, the 3-wire lead must be routed through the notch as shown.
</p>
&nbsp;  

* Place the middle plate over the black plastic corner standoffs, and slide the 3-wire lead onto the iRover connector on the main board. The red wire must be closest to the edge of the main board as shown in the photo. The clearance is a little tight so you may need to use needle-nose pliers or a similar tool.

![IMG_2527 055-3wireConnector, Add Highlights](https://github.com/Safecast/bGeigieNanoKit/blob/master/nano%20manual%20named%20pics/manual%20update%20Aug%202018%20small%20JPEG%20selects/055-3wireConnector1000pxAnnotated.jpg)
<p align="center">
Caption: The 3-wire lead must be connected with the red wire closest to the edge as shown
</p>
&nbsp;  

* Push the middle plate onto the black plastic corner standoffs, and attach the four remaining ones. They should be finger-tight.

![IMG_2477 054-MiddlePlateiRoverTop](https://github.com/Safecast/bGeigieNanoKit/blob/master/nano%20manual%20named%20pics/manual%20update%20Aug%202018%20small%20JPEG%20selects/054-MiddlePlateiRoverTop1000px.jpg)
<p align="center">
Caption: The middle plate with the iRover correctly mounted, and the plate attached to the black plastic standoffs.
</p>
&nbsp;  
&nbsp;  

<a href="#top">Back to top of page</a>
***

<a name="sensor"></a>
## 2.2 Sensor 
	
The pancake GM (Geiger-Müller) sensor is very delicate. Take care to protect the sensor membrane during the assembly process! Most bGeigie Nano kits are provided with a protective mesh screen already attached. If the one in your kit has not yet been attached, please complete [section 2.2.1 Sensor Screen Attachment](#sensor-screen-attachment) below before continuing.


<p align="center">
<img src="https://github.com/Safecast/bGeigieNanoKit/blob/master/nano%20manual%20named%20pics/manual%20update%20Aug%202018%20small%20JPEG%20selects/sensor-screen-small01%5Bnew%5D.jpg">
</p>  
<p align="center"
Caption: GM pancake sensor with a protective mesh screen attached.
</p>
&nbsp;  
Once the sensor has been connected to the battery it also presents an electric shock risk (about 500 volts! Yow!), so be very careful about touching it. Especially the iRover connection where the bare wire is soldered. Also take care not to let the bare wire touch the silver metal connector. The included shrink tubing is to help prevent that.

*A thin uninsulated silver cathode wire is initially coiled against the sensor case. Gently uncoil this and wrap it under the anode post and up out of the way. Making sure it doesnʼt touch the bare metal surface. See photo below.

* The sensor is attached to the middle place with double-sided foam tape. The etched outline on the plate may be enough to help you position it accurately, but we recommend you do a test ﬁt using the opening in the rear plate as a guide, as once attached it’s very difficult to re-do. Attach a couple of pieces of foam tape to the bottom of the sensor as shown in the photo, and before peeling the backing tape off, practice dropping the sensor into place. When youʼre sure you can do it accurately, peel the tape, drop it in place, and carefully push it down to ensure a secure bond. Then remove the rear plate for the following steps. 

![IMG_2481 056-SensorTape](https://github.com/Safecast/bGeigieNanoKit/blob/master/nano%20manual%20named%20pics/manual%20update%20Aug%202018%20small%20JPEG%20selects/056-SensorTape1000px.jpg)
<p align="center">
Caption: Foam tape attached to rear of sensor for mounting.
</p>
&nbsp;  
&nbsp;  

![IMG_2482 057-SensorInstall](https://github.com/Safecast/bGeigieNanoKit/blob/master/nano%20manual%20named%20pics/manual%20update%20Aug%202018%20small%20JPEG%20selects/057-SensorInstall1000px.jpg)
<p align="center">
Caption: Sensor installation. Note the rear plate temporarily installed to use as a placement guide. The silver cathode wire is carefully wrapped out of the way. It’s best to perform a few dry runs before peeling the backing from the foam tape.
</p>
&nbsp;  

* The sensor gets two connections to the iRover: the anode connection, which is the thick red wire with black connector, and the cathode connection, which is the thin, uninsulated silver wire. 

* Most iRovers have a small hole for connecting the cathode wire, but infrequently some will have a small wire loop or a metal bump. The photo shows the cathode wire placed into a hole-type connector. It will need to be trimmed to length (but not too short) and soldered into place. Needle-nose pliers may be helpful for threading the wire into the hole.

![IMG_2492 058-CathodeWireIn, Add Highlight](https://github.com/Safecast/bGeigieNanoKit/blob/master/nano%20manual%20named%20pics/manual%20update%20Aug%202018%20small%20JPEG%20selects/058-CathodeWireIn1000pxAnnotated.jpg)
<p align="center">
Caption: Placement of the cathode wire into the small hole in the iRover
</p>
&nbsp;  

* Slip the short length of shrink tubing onto the thick anode wire. The black anode connector is simply pushed onto the metal post, and should have a tight friction ﬁt. Slide the shrink tubing towards the sensor so that it covers the exposed metal on the anode post.

![IMG_2495 059-AnodeIn](https://github.com/Safecast/bGeigieNanoKit/blob/master/nano%20manual%20named%20pics/manual%20update%20Aug%202018%20small%20JPEG%20selects/059-AnodeIn1000pxAnnotated.jpg)
<p align="center">
Caption: Cathode wire soldered in place, and anode wire connected with shrink tubing slid into place.
</p>
&nbsp;  
&nbsp;  

![IMG_2500 060-SensorComplete](https://github.com/Safecast/bGeigieNanoKit/blob/master/nano%20manual%20named%20pics/manual%20update%20Aug%202018%20small%20JPEG%20selects/060-SensorComplete1000px.jpg)
<p align="center">
Caption: Sensor installed.
</p>
&nbsp;  
&nbsp;  
<p align="center">
<img height="500" width="360" src="https://github.com/Safecast/bGeigieNanoKit/blob/master/nano%20manual%20named%20pics/manual%20update%20Aug%202018%20small%20JPEG%20selects/061-ShrinkTubing1000px.jpg">
</p>
<p align="center">
Caption: The tubing can be shrunk using a heat gun or a lighter. Either way care is necessary not to damage the components and to prevent burns.
</p>
&nbsp;  
&nbsp;  

<a name="sensor-screen-attachment"></a>
### 2.2.1 Sensor Screen Attachment  

![Rename photo](https://raw.github.com/Safecast/bGeigieNanoKit/master/nano%20manual%20named%20pics/nailpolishtrick.jpg)

<b>NOTE</b>: This step is only necessary in cases where the sensor provided in the kit does not alreayd have the screen mesh attached.  
The copper mesh cover should be attached to the pancake sensor so that it protects the membrane. We've found that a thin coat of clear acrylic nail polish carefully applied to the edge of the mesh works well as an adhesive. It can also easily be removed later if needed by using nail polish remover. 

Use clear nail polish or "nail top coat," without glitter or other anything like that in it. Only a thin coat is needed. You should apply it to the edge of the mesh because it's easier to handle than the sensor. Carefully position it on the sensor as shown in the photo, and press down on it lightly with your finger for a minute or so until the polish starts to set. Let it dry for about 5 minutes. 

***

<a name="bottom-plate"></a>
## 2.3 Bottom Plate 

* Now is a good time to attach the rear plate, using 4 black plastic standoffs and nuts. 

![IMG_2509 062-BottomPlate](https://github.com/Safecast/bGeigieNanoKit/blob/master/nano%20manual%20named%20pics/manual%20update%20Aug%202018%20small%20JPEG%20selects/062-BottomPlate1000px.jpg)
<p align="center">
Caption: The bottom acrylic plate in place. It is fastened using four acrylic nuts.
</p>
&nbsp;  

*Check all the plates, standoffs, screws, and nuts now to make sure everything is where it should be. It all disassembles fairly easily if you need to change something. 

![063-StackImage01](https://github.com/Safecast/bGeigieNanoKit/blob/master/nano%20manual%20named%20pics/manual%20update%20Aug%202018%20small%20JPEG%20selects/063-StackImage011000px.jpg)
<p align="center">
Caption: Side view showing the proper stacking of plates and standoffs.
</p>
&nbsp;  
&nbsp;  

![IMG_2528 064-NanoUprigh](https://github.com/Safecast/bGeigieNanoKit/blob/master/nano%20manual%20named%20pics/manual%20update%20Aug%202018%20small%20JPEG%20selects/064-NanoUpright1000px.jpg)
<p align="center">
Caption: Completed Nano, right-side up
</p>
&nbsp;  
&nbsp;  

![IMG_2530 065-NanoUpsidedown](https://github.com/Safecast/bGeigieNanoKit/blob/master/nano%20manual%20named%20pics/manual%20update%20Aug%202018%20small%20JPEG%20selects/065-NanoUpsidedown1000px.jpg)
<p align="center">
Caption: Completed Nano, upside down
</p>
&nbsp;  
&nbsp;  

![IMG_2517 066-NanoTop](https://github.com/Safecast/bGeigieNanoKit/blob/master/nano%20manual%20named%20pics/manual%20update%20Aug%202018%20small%20JPEG%20selects/066-NanoTop1000px.jpg)
<p align="center">
Caption: Completed Nano, front view
</p>
&nbsp;  
&nbsp;  

![IMG_2518 067-NanoBottom](https://github.com/Safecast/bGeigieNanoKit/blob/master/nano%20manual%20named%20pics/manual%20update%20Aug%202018%20small%20JPEG%20selects/067-NanoBottom1000px.jpg)
<p align="center">
Caption: Completed Nano, back view
</p>
&nbsp;  
&nbsp;  

<p align="center">
<img src="https://github.com/Safecast/bGeigieNanoKit/blob/master/nano%20manual%20named%20pics/manual%20update%20Aug%202018%20small%20JPEG%20selects/068-NanoRight1000px.jpg">
</p>
<p align="center">
Caption: Completed Nano, right side
</p>
&nbsp;  
&nbsp;  

<p align="center">
<img src="https://github.com/Safecast/bGeigieNanoKit/blob/master/nano%20manual%20named%20pics/manual%20update%20Aug%202018%20small%20JPEG%20selects/070-NanoFrontEnd1000px%5Bnew%5D.jpg">
</p>
<p align="center">
Caption: Completed Nano, top end
</p>
&nbsp;  
&nbsp;  

<p align="center">
<img src="https://github.com/Safecast/bGeigieNanoKit/blob/master/nano%20manual%20named%20pics/manual%20update%20Aug%202018%20small%20JPEG%20selects/071-NanoBackEnd1000px%5Bnew%5D.jpg">
</p>
<p align="center">
Caption: Completed Nano, back end  
</p>
&nbsp;  
&nbsp;  

<p align="center">
<img src="https://github.com/Safecast/bGeigieNanoKit/blob/master/nano%20manual%20named%20pics/manual%20update%20Aug%202018%20small%20JPEG%20selects/069-NanoLeft1000px%5Bnew%5D.jpg">
</p>
<p align="center">
Caption: Completed Nano, left side
</p>
&nbsp;  
&nbsp;  

<a href="#top">Back to top of page</a>
***
***

<a name="pelican-case"></a>
# 3 PELICAN CASE 

The Pelican case is a standard Pelican Micro Case 1010 model. (The sticker with the manufacturer's logo can be peeled- and cleaned-off.) 

![IMG_2515 072-CaseLabel01](https://github.com/Safecast/bGeigieNanoKit/blob/master/nano%20manual%20named%20pics/manual%20update%20Aug%202018%20small%20JPEG%20selects/072-CaseLabel011000px.jpg)
<p align="center">
Caption: Using tape to remove label adhesive
</p>
&nbsp;  

The case has a removable rubber liner (black, yellow, blue or red). A hole must be cut in this removable rubber liner to ﬁt the pancake sensor. There is more than one way to do this: 

* Itʼs easiest to use the opening in the rear plate as a hole-cutting template. Push it snugly into the rubber liner, and trace the circular opening with a pen, pencil, or thin marker. Remove the liner from the case before cutting the hole in the rubber liner.

* Use an X-acto, Olfa, or similar knife to cut the liner hole. 
[[https://raw.github.com/Safecast/bGeigieNanoKit/master/nano%20manual%20named%20pics/cutting_liner.jpg]]
[[https://raw.github.com/Safecast/bGeigieNanoKit/master/nano%20manual%20named%20pics/beercantrick.jpg]]
<p align="center">
Caption: Cutting a hole in the Pelican case liner
</p>
&nbsp;  

Joe's Can Cutter Hack

![](https://raw.github.com/Safecast/bGeigieNanoKit/master/nano%20manual%20named%20pics/beercantrick.jpg) 
    Safecast community member Joe devised this hack to simplify cutting neat holes for the sensor in the rubber lining of the Pelican case. This method takes advantage of the fact that the sensor is almost exactly the same diameter as a standard aluminum drink can. To use this approach: 

        * Remove the top face of the can, using a sturdy knife or another method (Joe uses a razor saw).
        * Sharpen the thick aluminum edge slightly, as shown in the photo. It doesn't have to be extremely sharp to work.
        * Place the rubber liner on a block of wood or similar surface, and use the rear acrylic plate (the one with the hole for the sensor) to gauge or mark the position of the hole. 
        * Align the can carefully, push down hard with your palm, and rotate it slowly a couple of times. 

    This method requires a bit of a knack, but it makes the best holes!
  [[https://raw.github.com/Safecast/bGeigieNanoKit/master/nano%20manual%20named%20pics/front_plate_assembly.jpg]]

3. Put the liner back into the plastic case, and gently but ﬁrmly insert the assembled bGeigie Nano into the liner. Check that the sensor is properly aligned with the opening in the liner (alternatively, place the Nano into the liner and insert them together into the case). It should be a very snug ﬁt. Close the case. The clasp shuts tightly with a click. 

4. Eight clear, neoprene runners are provided in the kit. Place them on the four corners of the top and bottom sides of the case. While the runners are optional, they often make it easier to mount the device.  

#### Congratulations, your Nano kit assembly is finished! 

Here are a few additional options: 

- Strap(s) are also provided to make it easier to mount the Nano on a car or other vehicle.
(See [[#10 “Mounting tips” in Operation Manual|https://github.com/Safecast/bGeigieNanoKit/wiki/Nano-Operation-Manual]].)

In this conﬁguration, the bGeigie Nano is fully operational for most types of data gathering.

<p align="center">
<img src="https://github.com/Safecast/bGeigieNanoKit/blob/master/nano%20manual%20named%20pics/manual%20update%20Aug%202018%20small%20JPEG%20selects/01-%20Nano%2001b-800px%5Bnew%5D.jpg">
</p>
&nbsp;  
&nbsp;  

<a href="#top">Back to top of page</a>
***
***

<a name="additional-tests"></a>
# 4 Additional Tests 

<a name="counter-function"></a>
## 4.1 Counter Function 

To test the counter function with the sensor disconnected, use a knife blade or other small piece of metal to make a brief connection between the plus and middle pins on the triple-connector. The blue COUNT LED should light up, the speaker should click softly, and the display should show counts each time the pins are touched. 

If the blue LED doesn't blink, it was probably installed with the polarity reversed. Another possibility is that the polarity of the diode (D1) is wrong. Remove and solder those components again if necessary. 

<a name="sd-card"></a>
## 4.2 SD Card  

1. Because the SD card is only detected at startup, switch the power off ﬁrst.  
2. Insert the SD card.
3. When the unit powers up, a date/time reading should appear at the bottom of the left column (replacing NO SD CAD), but it will not be correct until the GPS has locked. 

<a name="gps-lock"></a>
## 4.3 GPS Lock

Test the GPS lock by putting the unit near a window while it's powered on. After a few minutes, the "No GPS" indicator will change to indicate the number of satellites it has locked to (e.g., "4 [upcaret]"). A height reading should also appear (e.g., "3m"). Since firmware version 1.3.0, Nano initiates a GPS reset procedure when there's no SD card inserted at boot time. To test the GPS lock, make sure you've inserted the SD card first. See the bGeigie Nano [Operational Manual](https://github.com/Safecast/bGeigieNanoKit/wiki/Operations-Manual) for more information.

<a name="battery"></a>
## 4.4 Battery

To test charging the battery, attach a mini-USB cable to the Fio, then to a computer or USB charger. A yellow charge light should glow visibly underneath the Fio. The light will go out when the battery is fully charged. 

<a href="#top">Back to top of page</a>
***
***

<a name="mounting"></a>
# 5 Mounting

**Mobile Sensor** 

When the Nano is mobile, the log mode display also shows height (m), distance traversed (km), and duration of measurement (hh:mm). 
  
**Car** 

To mount the Nano in a car, close the window on the straps. Tie the straps to an interior anchor or inside bar, or hang them over the window. Tie the strap to an anchor, rather than relying on the window lock.

**Bicycle** 

See the photos and YouTube video listed below to learn more about extra options for the bGeigie Nano (such as wireless capability, air quality sensors, and bicycle exercise sensors). 

- [Fukushimawheel at Tokyo Maker Faire Nov 3rd-4th 2013](http://www.youtube.com/watch?feature=player_embedded&v=nHpVq1szhz0)  
- [https://groups.google.com/forum/?hl=en#!topic/safecast-japan/2DqAoqkWAn8](https://groups.google.com/forum/?hl=en#!topic/safecast-japan/2DqAoqkWAn8)

**Helicopter Drone** 

- [Safecast Air Force Drone Program](http://blog.safecast.org/2013/05/safecast-air-force-drone-program/)

**Snow** 

To mount the Nano in the snow, see [http://blog.safecast.org/2012/02/measuring-radiation-in-snow/](http://blog.safecast.org/2012/02/measuring-radiation-in-snow/) 

<a href="#top">Back to top of page</a>  
***
***

<a name="notes"></a>
# 6 Notes

Schematics are available in Eagle format in the [[Safecast GitHub repository|https://github.com/Safecast/bGeigieNanoKit/tree/master/hardware]].

***CONGRATULATIONS!*** Report your build in the Devices discussion group. Help in Safecast efforts. Make good, safe use of this new tool. Enjoy!

P.S. - How long did your build take? Click on the photo for Peter Blakely's time-lapse video, ["bGeigie Nano assembly in 2 min"](http://vimeo.com/62926075). 

<a href="#top">Back to top of page</a>

Pictures to be used:
https://github.com/Safecast/bGeigieNanoKit/blob/master/nano%20manual%20named%20pics/sensor.jpg
