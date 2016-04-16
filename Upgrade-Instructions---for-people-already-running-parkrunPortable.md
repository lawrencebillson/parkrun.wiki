# How to upgrade your parkrunPortable 

### I'm currently running version 1.3 or earlier

There is no web based upgrade for these devices. The rough process is to:
* Copy the sysupgrade image (in the usbfiles.zip) via SCP onto the device
* Execute `sysupgrade -n <filename>`


### I'm currently running version 1.4 or later

There is a web based "upgrade from usb" option. This makes life fairly easy. 
* Copy the sysupgrade image into the root folder of a FAT32 formatted USB stick in a file called parkrunupgrade.bin
* Click on the "upgrade from usb" option on the web interface
* After about 3 minutes, your parkrunPortable should be running whatever firmware you put in the parkrunupgrade.bin file