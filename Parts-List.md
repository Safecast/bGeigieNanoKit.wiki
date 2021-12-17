# Table of Contents

1. [Parts List](#parts-list)
    1. [Large Parts](#large-parts)
    2. [Small Parts](#small-parts)
        1. [Resistors](#resistors)
        2. [Small Parts on the Small Parts Placement Guide](#small-parts-on-the-small-parts-placement-guide)
        3. [Additional Small Parts](#additional-small-parts)
        4. [Headers](#headers)
        5. [Fasteners and Spacers](#fasteners-and-spacers)
    3. [Obtaining Parts](#obtaining-parts)
        1. [Kit Order Fulfillment](#kit-order-fulfillment)
        2. [Distributor](#distributor)
2. [Accessories and Options](#accessories-and-options) 
3. [Licenses](#licenses)

## Parts List

See the [Nano Assembly Manual](https://github.com/Safecast/bGeigieNanoKit/wiki/Assembly-Manual) for placement guides and photos.

**Note:** At the time this project was released (2013) all of these parts were readily available. Since that time some of them have become more difficult to acquire. Where relevant, callouts have been made to identify and help you source these components.

### Large Parts

1. [[LND-7317 pancake Geiger|http://www.lndinc.com/products/17/]] (Available directly from LND over the phone: +1 516-678-6141)
2. Medcom IMI iRover HV board (Available directly from IMI +1 707-823-0336)
3. [[bGeigie Nano 1.1r5a PCB (printed circuit board)|https://oshpark.com/shared_projects/nrblhI8c]]. See the [[blog announcement|http://blog.safecast.org/2013/09/bgeigie-nano-pcb-available-now/]] of Nano's purple-color Community PCB available from OSH Park. (The color of the PCB that comes with the kit is blue.)
4. Arduino Fio ("Obsolete", but available from [[Sparkfun|https://www.sparkfun.com/products/10116]])
5. [[OpenLog|https://www.sparkfun.com/products/13712]]
6. [[Adafruit Ultimate GPS|https://www.adafruit.com/products/746]]
7. [[Monochrome 128x64 SPI OLED graphic display|https://www.adafruit.com/product/938]]. If you have issue with display it's possible that you have new version where Adafruit change default interface from SPI to I2C. In this situation it's possible to change it on SPI by cutting of J1, J2 connection on back side of the display.
8. 2000mAh 3.7V 7.4Wh lithium polymer battery (Li-Po)
9. [[Pelican 1010 micro-case|http://www.pelican.com/us/en/product/watertight-protector-hard-cases/micro-case/standard/1010/]]

### Small Parts

#### Resistors 

The kit contains a total of 11 ¼ Watt resistors. The resistors come in six different types: 

1. 047     Ohm , x1 ;  (R7)
2. 001   k Ohm , x4 ;  (R2; R4; R10; R12)
3. 004.7 k Ohm , x2 ;  (R5; R9)
4. 009.1 k Ohm , x1 ;  (R1) 
5. 047   k Ohm , x2 ;  (R3; R8)
6. 100   k Ohm , x1 ;  (R6)


#### Small Parts on the Small Parts Placement Guide

The following parts are listed on the [[Small Parts Placement Guide|https://raw.github.com/Safecast/bGeigieNanoKit/master/nano%20manual%20named%20pics/v1.0r2_page1.jpg]].

1. Capacitors, 100nF Ceramic 50V x3  (C1, C2, C3)
2. Diode 1N4148 
3. Dual-Dipswitch 
4. LED, blue (Count)
5. LED, red (Log/alarm)
6. Piezo buzzer (Murata PKM13EPYH4000-A0) (B1)
7. Push button (S5)
8. On/off switch (power)
9. Toggle Switch (mode) (NKK A12JH) (S3)
10. Transistor 2sc1815 (T1)

#### Additional Small Parts

1. Audio port connector 3.5 mm 

#### Headers 

1. One 40-pin length male header
2. One 19-pin length male header
3. One 10-pin length angled male header
4. One 6-pin length female header 
5. One 8-pin length female header

#### Fasteners and Spacers

1. Black Plastic 10mm long, with hexagonal standoffs (x12)  
2. Clear plastic screws and nuts, to fasten black standoffs
3. Various stainless steel standoffs, screws, and nuts (for connecting boards; e.g., the two nuts used to secure the LED display to the Nano are size M2)
4. Double-sided foam/mounting tape
5. Non-static plastic square (insulation to protect battery)
6. Strap(s) for mounting
7. Clear neoprene feet (runners or pads) (x8)
8. Laser-cut panels (3 cut plates: rear, middle, front) 


For those sourcing their own parts: 

1. Open [[the GitHub repository containing the templates for laser cutting|https://github.com/Safecast/bGeigieNanoKit/blob/master/lasercut%20files/standard%20nano%20editable.ai]].
2. Click on RAW to download the *"standard+nano+editable.ai"* file from GitHub. (To view this Adobe Illustrator file, rename the extension from *.ai* to *.pdf*, and then open it with your PDF reader.) 
3. The average thickness of the three plates is 2.0mm. 

Note that, according to Devices Group member Pieter, if all three plates have a thickness of 2.5mm, the Pelican case won't close. 1.5mm will work better. Another option is to cut one of the plates (preferably the middle one) from 2.5, and the other from 1.5mm to get a better "fit." If you need access to a laser-cutting machine or would like the address of a reasonable web order service, try searching the Internet, or asking around locally. You can also post to the [Devices Group](https://groups.google.com/forum/#!msg/safecast-devices) or email support at [info@safecast.org](mailto:info@safecast.org).

### Obtaining Parts

#### Kit Order Fulfillment 

To request missing/replacement kit part(s) by air mail, contact [info@safecast.org](info@safecast.org). You can also try searching the web for sources of DIY electronics.

#### Distributor

[[KitHub|https://shop.kithub.cc/collections/environmental-monitoring-kits/products/safecast-bgeigie-nano]] is currently the only distributor of the bGeigie kit. Some of the individual components are also available from this site.

Alternatively, you can acquire parts separately and source your own kit. All parts are available off the shelf. A purple version [[bGeigie Nano PCB|http://blog.safecast.org/2013/09/bgeigie-nano-pcb-available-now/]] is available at [[OSH PARK|https://oshpark.com/shared_projects/nrblhI8c]]]. 

Keep in mind that, depending on your sources, buying all of the parts at retail may cost as much or as the complete kit. Aside from the sources listed above, [[Digi-Key|http://digikey.com]] in the USA can provide many specific components from daughterboards to specific resistors, diodes, headers, spacers, etc. which can reduce some shipping costs.

***

## Accessories and Options

**FTDI Breakout Board 3.3V**

A small tool necessary for loading firmware upgrades and fixes. Here are a few options:

- [[Adafruit FTDI Friend + Extras - v1.0|https://www.adafruit.com/products/284]]
- [[GearMo USB to 3.3v TTL Header Like FTDI TTL-232R-3V3 With Windows 10 Support|http://www.amazon.com/GearMo%C2%AE-3-3v-Header-like-TTL-232R-3V3/dp/B004LBXO2A]] 

**[[Pocket AVR Programmer|https://www.sparkfun.com/products/9825]]** 

This is for technical users who would like to program the Nano firmware. To learn more, see [“Set Up System on Mac OS X”](https://github.com/Safecast/SafecastBGeigie), visit your local hackerspace, network with the [Devices Group](https://groups.google.com/forum/#!msg/safecast-devices), or read the Arduino programming manuals on sites like [Arduino](https://www.arduino.cc/) and [Adafruit](https://www.adafruit.com/).
**Low-Voltage Bluetooth Wireless Option**

The [[BLEBee v1.0.1 board|http://www.seeedstudio.com/depot/bluetooth-bee-p-598.html]]  and iOS app [[BLExplr|https://itunes.apple.com/us/app/blexplr/id524018027?mt=8]] designed by Dr. Michael Kroll offer a low-voltage Bluetooth option. This component is obsolete and may be difficult to acquire. Alternatives are being investigated.

For more on this option, see the [[product page|http://www.mkroll.mobi/?page_id=1070]], the [[BLEBee product forum|http://forum.mkroll.mobi/]], and the [[Safecast announcement|https://www.facebook.com/media/set/?set=a.628182673894097.1073741830.196772350368467&type=1]]. 

**[[BoPET (Mylar) film|http://en.wikipedia.org/wiki/BoPET]] and/or Cut-Away Case for alpha-/beta Window or beta/gamma Window**

[According to user Joe Moross](https://groups.google.com/forum/#!msg/safecast-devices/8a_aJ3otQCw/0dUudUVHXBEJ), "As the plastic case blocks alpha and beta particle radiation, a hole (40 to 45mm in diameter) for a custom alpha-/beta-window can be bored in the case over the sensor.  Emergency 'space blankets' are a good source for thin aluminized Mylar...The thickness should be between 10 and 30 microns. Thinner than 10um and it's too fragile. Thicker than 30um and you'll block all the alpha particles and noticeably attenuate the betas as well. Optionally the Nano can be fitted with a beta/gamma-only window, which is less fragile...You can use duck tape to seal the film over the hole as we did on the earliest bGeigies. Or, if you want a neater appearance, try searching hobby stores for model airplane covering film. The "chrome" film is aluminized BoPET (expanded Mylar) usually 25um thick. It also has a thin layer (~5um) of thermoplastic adhesive...The mylar a/b window is only useful where there are sufficient airborne particles."

**Extras for Charging the Nano's Battery**

Hikers might be interested in using an [[nPower® PEG portable solar charger|http://www.npowerpeg.com/]]. Alternatively, you can use [[Lithium/Iron Disulfide AA batteries (Li/FeS2)|http://www.batteryspace.com/prod-specs/CEV-L91.pdf]] and a 2xAA->USB charger, such as the [[Arisuti ALICITY AD28S|http://www.yodobashi.com/%E3%82%A2%E3%83%AA%E3%82%B9%E3%83%86%E3%82%A3-ALICITY-AD28S-%E3%82%B9%E3%83%9E%E3%83%BC%E3%83%88%E3%83%95%E3%82%A9%E3%83%B3%E7%94%A8-%E3%83%AA%E3%83%81%E3%82%A6%E3%83%A0%E4%B9%BE%E9%9B%BB%E6%B1%A0%E4%BA%A4%E6%8F%9B%E5%BC%8F%E5%85%85%E9%9B%BB%E5%99%A8-%E5%8D%983%C3%972%E6%9C%AC%E3%82%B3%E3%83%BC%E3%83%89/pd/100000001001489695/]]. 

[[Wireless chargers (5V 500mA)|http://smart-prototyping.com/index.php?route=product%2Fproduct&path=65_80&product_id=211]] are also available. To learn more, consult the devices thread [[Wireless charger for bGeigieNanoKit...|https://groups.google.com/forum/?hl=en#!topic/safecast-devices]]. Some of our community members prefer [[Qi|http://www.qiwireless.com/]]. If you don't have a spare USB port on your computer, you can use a [[USB LiPoly Single Cell Battery Charger|https://www.sparkfun.com/products/10161]]. If there's no possible recharge, you can always use a spare. Bring double-sided tape, solder, and tools to switch to your reserve battery. 

You may also wish to add a **GPS External Antenna**.

***

## Licenses

The hardware developed by Safecast is open source. You are free to open, manipulate, hack, break, and/or improve anything.


All copyrightable, non-text works, hardware reference design, etc. are published under a Creative Commons Attribution Share Alike License.


You are free to copy, edit and republish these, but you must make it clear we are the original source and must publish under this same license. You can’t copyright anything you make based on our work.


All the copyrightable functional works of our hardware designs are published under BSD.


All the patentable functional works of our hardware designs are published under an XL1.0 Cross License.