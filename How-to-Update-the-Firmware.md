# Table of Contents

1. [Introduction](#introduction)
2. [Loading the Nano Firmware](#loading-the-nano-firmware)
    1. [Mac OS X](#mac-os-x)
        1. [Build the Firmware From Scratch](#build-the-firmware-from-scratch)
        2. [Use a Prebuilt Image](#use-a-prebuilt-image)
        3. [Use the Uploader App](#use-the-uploader-app)
    2. [Linux](#linux)
    3. [MS Windows 7](#ms-windows-7)
3. [Updating the Text Files on the SD Card](#updating-the-text-files-on-the-sd-card)
    1. [Editing the Safecast Text File to Set Up the Wifi Connection](#editing-the-safecast-text-file-to-set-up-the-wifi-connection)
    2. [Other Files on the Micro-SD Card](#other-files-on-the-micro-sd-card)
4. [About the Safecast API](#about-the-safecast-api)

## Introduction

Firmware is software that’s embedded in a device or piece of hardware. Before using your device, you will need to load Nano firmware upgrades & fixes. You'll also need to configure the text files that come on your SD card.

**bGeigie Nano firmware loading (installation) requires:**
- an **FTDI breakout board 3.3V** (a small accessory tool: i.e. this [[one| https://www.sparkfun.com/products/9873]]; that [[one|https://www.adafruit.com/products/284]], or; combined in USB cable [[another one|http://www.amazon.com/GearMo%C2%AE-3-3v-Header-like-TTL-232R-3V3/dp/B004LBXO2A]]);
- a short length **USB-to-miniUSB cable**;
- the Nano power switch turned **OFF** before connecting (powers up from the FTDI breakout connection to computer's USB);
- **FTDI and AVR drivers** and the current version **Nano firmware**, which is the .hex file in the [[bGeigieNanoKit repository|https://github.com/Safecast/bGeigieNanoKit]]. ((1c)-mac uploader app automatically retrieves all software; (2) MS-Win XLoader includes AVR).

(See relevant photos at Sparkfun [[Arduino Fio |https://www.sparkfun.com/products/10116]], Arduino [[Fio Programming|http://arduino.cc/en/Main/ArduinoBoardFioProgramming]] or at Setup System programming bGeigie [[README.md|https://github.com/Safecast/SafecastBGeigie]].) 

## Loading the Nano Firmware

### Mac OS X

#### Build the Firmware From Scratch
*(For learning to compile source code, see http://www.ladyada.net/learn/avr/setup-mac.html.)*

1. Install the latest FTDI serial driver: [http://www.ftdichip.com/Drivers/VCP/MacOSX/FTDIUSBSerialDriver_v2_2_17.dmg](http://www.ftdichip.com/Drivers/VCP/MacOSX/FTDIUSBSerialDriver_v2_2_17.dmg)
2. Install Arduino sources: [https://arduino.googlecode.com/files/arduino-1.0.4-src.tar.gz](https://arduino.googlecode.com/files/arduino-1.0.4-src.tar.gz)
3. Install CrossPack for AVR Development (contains avrdude command and AVR cross-compiler): http://www.obdev.at/products/crosspack/index.html
4. Edit your environment $HOME/.bashrc to add the following lines:

         export ARDUINODIR=$HOME/arduino-1.0.4/
         export BOARD=fio

5. Restart a new terminal window

**Build and Upload the bGeigieNano Software**

6. Download the latest software: [https://github.com/Safecast/bGeigieNanoKit/archive/master.zip](https://github.com/Safecast/bGeigieNanoKit/archive/master.zip)
7. Build and upload the software:

         cp -r libraries $HOME/arduino-1.0.4/
         make
         make upload

#### Use a Prebuilt Image

1. Install the latest FTDI serial driver: http://www.ftdichip.com/Drivers/VCP/MacOSX/FTDIUSBSerialDriver_v2_2_17.dmg
2. Install CrossPack for AVR Development (contains avrdude command and AVR cross-compiler): http://www.obdev.at/products/crosspack/index.html

**Upload the bGeigieNano Software**

3. From the terminal, type the following commands.

- To find which USB device the Arduino is connected on (you should get something like /dev/tty.usbserial-A700eYeV):

         ls /dev/tty.usbserial*

- To download the latest firmware for Arduino Fio:

         wget https://github.com/Safecast/bGeigieNanoKit/raw/master/bGeigieNano.hex

- To upload the firmware to the Arduino Fio

         /usr/local/bin/avrdude -DV -p atmega328p -P /dev/tty.usbserial-A700eYeV -c arduino -b 57600 -U flash:w:bGeigieNano.hex:i


#### Use the Uploader App
The bGeigeiNano_V1.#.#_uploader.app.zip is in the [[Nano firmware master repo|https://github.com/Safecast/bGeigieNanoKit/blob/master/]], at the bottom of folder next to the current firmware hex file.  This uploader app will retrieve all software necessary for the build including the fdti driver.  
  
1. With the Nano powered OFF, connect the FTDI breakout board 3.3V to your Nano fio pins (as described in tutorials at top)
2. Connect a short-length USB cable to the mini USB on the breakout board and to the USB on your Mac.
2. On your Mac, browse to the "bGeigeiNano_V1.#.#_uploader.app.zip" executable unzip file.  Click on the executable file's [[view RAW button|https://github.com/Safecast/bGeigieNanoKit/blob/master/bGeigeiNano_V1.3.5_uploader.app.zip?raw=true]] to download the app's executable self-opening zip file.

    Alternatively, if you're rowsing in [[the Nano firmware master repo|https://github.com/Safecast/bGeigieNanoKit/blob/master/]], you first need to click once on the current *_V1.#.#.uploader.app.zip file to open the executable file page to see the "view RAW" (download) button.

3. Click on the downloaded *.uploader.app.zip executable self-opening file to unzip the app.

4. Find and click on the unzipped file "bGeigieNano_V1.#.#_uploader.app" (e.g. the current version "bGeigeiNano_V1.3.4_uploader.app").  The firmware will be flashed or loaded. The Nano should soon power up with the new firmware version number displayed in the top line of the splash screen "bGeigie Nano 1.#.#". If not, try again. 

5. Go to **general re-initialization** for GPS Reset (at top).

----
### Linux
*Although Linux users may not need a guide to load Nano firmware, ftdichip.com has [[ftdi driver installation guides|http://www.ftdichip.com/Support/Documents/InstallGuides.htm]] including [[Linux|http://www.ftdichip.com/Support/Documents/AppNotes/AN_220_FTDI_Drivers_Installation_Guide_for_Linux%20.pdf]].*

---- 
### MS Windows 7

1. You will need to have the [FTDI driver](http://www.ftdichip.com/Drivers/VCP.htm). The driver allows for communication between the Nano Fio and the computer over the breakout board and a USB cable. 
2. Plug the FDTI breakout board onto the 6 pin header, and then plug the recharging USB cable into your computer. The Nano will power up by itself (even though the Nano power switch is off). Note that you must use the 3.3V FTDI cable and insert it properly at the angled header pins on the FIO board. Make sure to follow pinout labels for which end is for the black wire, and which is green.
3. Then run X-loader, select COM port, and then browse to HEX file (the **current version of the Nano firmware**  which is the [[bGeigieNano.hex file|https://github.com/Safecast/bGeigieNanoKit/blob/master/bGeigieNano.hex]] in the [[bGeigieNanoKit repository|https://github.com/Safecast/bGeigieNanoKit]]. 

Notes:

- Leave the Nano power switch OFF when connecting the USB to the PC.

- If you get the FTDI cable with the LED in the USB end, you will see light flashing when there is power and traffic while uploading happens. This helps as Xloader had a habit of getting hung up on first few attempts and would display "Uploading" when it had crashed until told to 'end task' through task manager.

- Restart after the drivers load automatically on Windows 7 Pro after first connecting FTDI cable and Nano.  You may not need the drivers from the mini CD that came with cable.

- The hex file contains the firmware. Its GitHub address has been noted above in the Oct win-7 thread,  link and location of the firmware hex file (the **current version of the Nano firmware**  which is the [[bGeigieNano.hex file|https://github.com/Safecast/bGeigieNanoKit/blob/master/bGeigieNano.hex]] in the [[bGeigieNanoKit repository|https://github.com/Safecast/bGeigieNanoKit]]. The Xloader uses a copy of that file on your drive. So first browse to that current bGeigieNano.hex in the GitHub archive. Press RAW button to see just the text. With notebook or a plain ASCII text editor, copy all that text into some anyfilename.hex on your drive, a TXT file with the extension “.hex”, the nano firmware file for XLoader.  The easiest location for the hex file is in the same XLoader folder.

- The Arduino Fio uses ATmega328, according to the [[Sparkfun page|https://www.sparkfun.com/products/10116]] and this [[Arduino list|http://en.wikipedia.org/wiki/List_of_Arduino_boards_and_compatible_systems]].

- The [[arduino.cc website|http://arduino.cc/]] has well-recommended guides and help. 

AFTERWARDS **general re-initialization** for GPS Reset: Note for v.1.3.2 and higher: After you have applied the new firmware, you will need to reset the GPS unit to factory settings. To do so, remove the SD card and power on the nano. Wait for a minute, and then switch off the nano. The display will show a warning "No SD Card/GPS reset".  Insert the SD card and then switch on the nano and take it outside. The first GPS lock may take some time (a couple of minutes is typical but can be longer) Once locked, the next time you switch on, the lock should be immediate. *(Also in the [[Operation Manual|https://github.com/Safecast/bGeigieNanoKit/wiki/Nano-Operation-Manual]], see #4. Logging Mode: GPS Reset general re-initialization.)* 

## Updating the Text Files on the SD Card

The SD card comes with two pre-loaded files, config.txt and safecast.txt.

If the files are corrupted or deleted from the micro SD card, the Nano will not work properly.  A new micro SD card has to have FAT format and these two files in the root. Keep a backup.  Default settings are available online at [https://github.com/Safecast/bGeigieNanoKit/tree/master/SD%20card](https://github.com/Safecast/bGeigieNanoKit/tree/master/SD%20card)

You do not need to make any changes to config.txt. In the next step, you will edit the safecast.txt file to configure your wifi connection. You will also need to enter your Safecast account information and API key.

### Editing the Safecast Text File to Set Up the Wifi Connection

1. Insert the SD card into your computer.
2. Open the safecast.txt file in a text editor that uses ASCII encoding (UTF-8 encoding will cause errors). We recommend using [Textmate](http://macromates.com/) for Mac and [EditPad Lite](http://www.editpadlite.com/) for Windows. Both of these editors are free. 
3. Edit the safecast.txt to include your:
    * Safecast username
    * Wifi ID and password
    * Safecast API key
4. Save the file.

After completing these steps, your safecast.txt file should look like this:

![](https://dl.dropboxusercontent.com/u/46299238/KitHub/safecast-txt.png)

The second to last line, opcn2_ids, contains information about the particulate sensor. The last line contains IDs for the humidity and temperature sensors.

### Other Files on the Micro-SD Card

The micro-SD card comes with Apple disc system files and folders. The file names for these begin with a dot. [Non-Apple devices users can delete these apple system files. Although there's plenty of space to leave the small files on the 2gb Micro SD card. The main thing is to keep the two Nano configuration files.]

## About the Safecast API

Your device is designed to submit data to the Safecast database through the Safecast API. To enable data submission, you’ll need to obtain an API key. The key is a credential that gives you access to the API, much like a username and password give you access to an email account. [Register on the Safecast site](https://api.safecast.org/en-US/users/sign_up) to get an API key. 

You can learn about how the Safecast API works by visiting the [API documentation](https://api.safecast.org/). *Expert users may edit the calibrated nuclide efficiency fields like CPMF (counts per minute factor Cs137) with CPMN (counts per minute nuclide Cs137), but not for submitting data -- not without first consulting the Safecast API dataset.