Firmware is software that’s embedded in a device or piece of hardware. The SD card comes with two pre-loaded files, config.txt and safecast.txt.

If the files are corrupted or deleted from the micro SD card, the Nano will not work properly.  A new micro SD card has to have FAT format and these two files in the root. Keep a backup.  Default settings are available online at [https://github.com/Safecast/bGeigieNanoKit/tree/master/SD%20card](https://github.com/Safecast/bGeigieNanoKit/tree/master/SD%20card)

You do not need to make any changes to config.txt. In the next step, you will edit the safecast.txt file to configure your wifi connection. You will also need to enter your Safecast account information and API key.

## Editing the Safecast Text File to Set Up the Wifi Connection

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

## Other Files on the Micro SD Card

The micro-SD card comes with Apple disc system files and folders. The file names for these begin with a dot. [Non-Apple devices users can delete these apple system files. Although there's plenty of space to leave the small files on the 2gb Micro SD card. The main thing is to keep the two Nano configuration files.]

## About the Safecast API

Your device is designed to submit data to the Safecast database through the Safecast API. To enable data submission, you’ll need to obtain an API key. The key is a credential that gives you access to the API, much like a username and password give you access to an email account. [Register on the Safecast site](https://api.safecast.org/en-US/users/sign_up) to get an API key. 

You can learn about how the Safecast API works by visiting the [API documentation](https://api.safecast.org/). *Expert users may edit the calibrated nuclide efficiency fields like cpmf (counts per minute factor Cs137) with cpmn (counts per minute nuclide Cs137) -- but not for submitting data, not without first consulting the Safecast API dataset.??*