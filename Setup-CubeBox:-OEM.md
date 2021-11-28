If you are computer manufacturer, OEM setup may be useful for you.  
That's setting up factory settings.
# Uses of OEM
OEM can be used for lots of thingh. Such as:
* Change default wallpaper
* Change theme settings
* Change boot logo
* Set factory logo
* Change settings
* Change device configuration, import drivers
* Import packages
* Install pre-installed software
# Enter OEM configuration
After rebooting CubeBox when installed, setup console will appear. This is non-oem general setup.  # 
To enter OEM setup, you must run this command:
```
reboot -r -oem
```
After running this, computer will reboot again. This time to GUI. 
Everything is going to be configured using Terminal. You can find it on desktop.
# Setting company information
## 1. Set company name
```
oem -company --name <company name here>
```
## 2. Set company contact email
```
oem -company --contact ---email <company email here>
```
## 3. Set company phone number
```
oem -company --contact ---phone ----country <country code here>
oem -company --contact ---phone ----phone <phone number here>
```
## 4. Set company address
```
oem -company --address ---country <country code here>
oem -company --address ---municipality <name here>
oem -company --address ---street <street name + number>
oem -company --address ---postal <postal number here>
```
## 5. Set company website
```
oem -company --website <URL address here>
```
## 6. Set company logo
```
oem -company --logo <directory.../filename.png>
```
Only PNG is supported 210x210px
## 7. Set company opening hours
```
oem -company --hours ---monday <from> <to>
oem -company --hours ---tuesday <from> <to>
oem -company --hours ---wednesday <from> <to>
oem -company --hours ---thursday <from> <to>
oem -company --hours ---friday <from> <to>
oem -company --hours ---saturday <from> <to>
oem -company --hours ---sunday <from> <to>
```
All time in hh:mm format here!
# Setting device information
It may be useful too.
## 1. Serial number
```
oem -serial <S/N here>
```
## 2. Made in
```
oem -madeIn <country code>
```
## 3. Model
```
oem -model <model name>
```
# Boot settings
## 1. Change bootloader prompt timeout
```
oem -bootloader --timeout <duration>
```
Minimum is 0, maximum is 65981190.  
0 makes bootloader invisible for user,  
65981190 means infinite waiting.
## 2. Change boot logo
```
oem -bootloader --picture <directory.../filename.png>
```
210x210 PNG only!