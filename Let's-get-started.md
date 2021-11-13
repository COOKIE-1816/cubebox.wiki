# Minimal requirements
- BIOS
- 12GB hard drive
- 1024MB of RAM Memory
- x86 architecture CPU
# Requirements for a good setup
- BIOS
- 1TB hard drive
- 4GB of RAM Memory
- x86 architecture CPU
# Making an installation drive
If you complete all the requirements, you can install CubeBox.  
You need an empty USB flash disk.  
Step 1: Format the flashdisk  
![Format usb flash disk](https://github.com/COOKIE-1816/cubebox/blob/main/res/usb_format.jpg)
Source: https://wiki.odroid.com/odroid-h2/hardware/h2_bios_update  
Flask disk will be fat32 and will be have default allocation size. Quick format is good enough. 
Step 2: Apply the [image](https://github.com/COOKIE-1816/cubebox/tree/main/images).  I suggest you to use [Rufus](https://rufus.ie/).  
![Make usb bootable](https://github.com/COOKIE-1816/cubebox/blob/main/res/images.png)  
You need to select target flash disk. In Boot Selection we'll be select iso image.  
Choose Master Boot Record (MBR) scheme.  
Filesystem will be FAT32. 
You also have to choose iso image. Then just wait until process will be completed.
# Boot from installation media
If process is finished, reboot your computer. 
We need to boot computer from USB drive.  
Hold ESC while you see brand logo. You will went to bios setup utility.  
![Boot override](https://github.com/COOKIE-1816/cubebox/blob/main/res/IMG_20211113_094457.jpg)  
Go to Save & Exit tab (using arrows) and under Boot Override, select installation media USB. 