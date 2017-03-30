## Modes

The bGeigie Nano has three modes.

| bGeigie Mode         | xGeigie Mode | iGeigie Mode  |
| -------------------- |--------------| ------------  |
| Mobile radiation sensor logging with display indicators for CPM and µSv/h, number of satellites locked, altitude (m), distance traversed (km), total duration of measurement (h:m) and time stamp (dd:hh:mm:ss)  |  Geiger counter (no logging) with display indicators for µSv/h dose-rate (Cs137), max dose-rate, dosimeter, CPM, Bq/m2 (Cs137), time stamp, and alarm LED  | iPhone-compatible output for Safecast iOS app (geiger bot): shows dose rate, mapping and can upload data realtime to Safecast API  |

* There's a **hot switch** for switching between bGeigie (logging) and xGeigie (no logging) modes. Data recording will be paused in xGeigie mode.

## Part Specifications

| Part          | Description | 
| ------------- |-------------| 
| [[LND 7317|http://www.lndinc.com/products/17/]] sensor  | “Pancake” Halogen-Quenched Geiger-Mueller (GM) tube; 2”; Effective diameter 1.75” (45 mm); Mica window density 1.5-2.0 mg/cm2; capable of detecting Alpha-, Beta- and Gamma-radiation. With Medcom iRover controller and HV (high voltage) supply. | 
| Alarm LED | Activates when radiation level meets the warning level you've set. The level ranges from 0 to 99,999 CPM (maximum to about 1mSv/h dose rate).    |
| Dual CPU from Atmel/Arduino | The [[Arduino Fio|http://arduino.cc/en/Main/ArduinoBoardFio]] board is based on the Atmel AVR ATmega328P microcontroller. Open-source software. |
|   OLED display  | 128×64 high contrast, two OLED display sizes supported  |
|  Blue Indicator LED  |  for every nuclide detected  |
|  Red Indicator LED*  |  for “recording” (bGeigie mode) or “alarm” (xGeigie mode) indicators  |
|  Orange indicator LED  | for charge status  |
|  Buzzer  | Can be switched off  |
|  Battery status indicator  |  2000mAh 3.7V 7.4Wh Lithium Polymer battery** (Li-Po) for about 40-hours nonstop operation in bGeigie mode; mini-USB rechargeable  |



| Wee wifi module | ESP8266 Wee Serial Wifi Module For Arduino |
| GPS Module | -165 dBm sensitivity, 10 Hz updates, 66 channels |
| SD card | 2Gb micro-SD card; parameters configurable through settings file on micro-SD card (according to Safecast API geo-tagged logging format, customizations, etc.) |  
|  3.5 mm Apple audio data communication cable and jack  |  sends pulses to Safecast iOS app  |
|  Realtime clock  |  |
|  Pelican 1010 micro case  |  Clear plastic, hinged cover and strong latch. Water-resistant (not for submerging), crushproof, and dust proof when closed. Removable liner (in yellow, black, blue, or red). With strap, plastic buckle and carabiner (spring hook) for easy carry or secure mounting on vehicle. (Compact size fits some bicycle cases.) 
*       **Dimensions**: see http://www.pelican.com/cases_detail_specs.php?Case=1010 
*	**Function button** (user assignable)  |
|  Wireless option** – BLE-enabled bluetooth, 802.15.4 or Wifi supported through Xbee socket  |  send data wirelessly to bGeigie Ninja or smartphone. Wireless components not included in this kit. (On wireless and other developments, see the [[Safecast Devices Discussions and Support group|https://groups.google.com/forum/?hl=en#!forum/safecast-devices]], thread entitled [["enticing looking socket on bGeigie Nano"|https://groups.google.com/forum/?hl=en#!topic/safecast-devices/ZUurezK2aaE)]], which began on 2013-06-29.  |






## Features

*	**Dual use modular design** – main unit can be taken out of case for α-, β-detection, for careful use as surface contamination spot meter 
*       **Operating Range**: μSv/h**: .000 to 1,000 ; mR/hr: .000 to 100 ; CPM: 0 to 350,000  
*       **Accuracy**: +/- 10% typical, +/- 15% maximum   [* as with Onyx ?]  
*       **Temperature Range** -20 to +50 C, -4 to +122 F   [* as with Onyx ?] 



*  Calibration (in progress, TBA*) - Cesium-137 (gamma from daughter metastable Barium) 
*  Gamma Sensitivity -  334 CPM per uSv/h (3340 CPM per mR/hr) referenced to Cs-137
*  Certifications - (in progress, TBA*) 

Further information is available at the [Nano catch-all landing page](http://blog.safecast.org/bgeigie-nano/).  Other wiki pages include [[nano parts-and-accessories|https://github.com/Safecast/bGeigieNanoKit/wiki/Parts-and-accessories]]. 

