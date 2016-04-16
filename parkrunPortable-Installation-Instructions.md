By Lawrence Billson & Dominic Watkins

## You will need:
* A Kingston MLWG2 wireless router
* A USB memory device
* A computer with:
     * WiFI 
     * Terminal emulation software (e.g. PuTTY) or ‘terminal’ on Mac OSX


> PuTTY for Windows is free, awesome and can be downloaded from [here](http://www.chiark.greenend.org.uk/~sgtatham/putty/download.html). You don't need to install PuTTY - just download _putty.exe_ from the above link and leave it running in the background. 
***
>Terminal is already installed as part of Mac OSX. Press F4 and type `terminal` and it should show up.

## The process flow:
* Prepare a USB flash drive with the parkrunPortable software
* Install parkrunPortable on the MLWG2 from the USB flash drive
* Testing

## Prepare a USB flash drive with parkrunPortable software
1. Format your USB memory to be FAT32
2. Download the USB stick software from github [https://github.com/lawrencebillson/parkrun/raw/master/tmp/usbstick.zip](https://github.com/lawrencebillson/parkrun/raw/master/tmp/usbstick.zip)
3. Unzip the files and copy them into the root folder of your USB stick - make sure they're not hidden in a folder, they absolutely must be in the root

## Install OpenWRT on your MLWG2 
1. Confirm that your MLWG2 is completely powered off (no LEDs lit) 
2. Confirm that your MLWG2 is NOT connected to a wired network.
3. Insert the USB memory into the MLWG2. 
4. Hold down the power button on your MLWG2  until the **blue** lights come on
5. After waiting for the MLWG2 to boot (the blue light stops flashing), connect to the _MLWG2-???_ from your WiFi computer. The ??? is based on the MLWG2's serial number and will be different for each person.
6. Telnet to 192.168.201.254 - 
     * On a Windows PC, run PuTTY, in the "Host Name (or IP address)" box, enter 192.168.201.254, select "Telnet" as the connection type, then click "Open"
     * On a Mac, open terminal and type `telnet 192.168.201.254` then enter 
7. Login with the username: `admin` and press return.  You will be greeted with a _#_ prompt.
8. To copy the OpenWRT software onto the MLWG2s flash memory copy and paste each of these commands one at a time. When the 
(e)/(w) at the end stops switching they are finished:

> To paste text in PuTTY - Click inside the window to make it active, then click the right mouse button to paste


`mtd_write write /media/USB1/openwrt-15.05.1-ramips-mt7620-mlwg2-squashfs-sysupgrade.bin KernelA`

Then copy and paste:

`mtd_write -r write /media/USB1/openwrt-15.05.1-ramips-mt7620-mlwg2-squashfs-sysupgrade.bin KernelB`

> You may see PuTTY or your telnet session error with a 'connection aborted' message. This is because the MLWG2-??? network goes away when the MLWG2 reboots.

After the copy has finished, the MLWG2 will reboot and automatically install the software. This takes about 3-4 minutes. You'll see the blue light flash and go solid. Your MLWG2 is now a parkrunPortable.



##Testing
1. Connect to the _parkrunPortable_ wireless LAN, password: `bushypark`
2. You can remove the USB stick and close your terminal/PuTTY session
2. Copy this address into your web browser: `192.168.2.1`
3. You should now see the controls for parkrunPortable in your browser window!
4. Read [Bron's Instructions](https://github.com/lawrencebillson/parkrun/raw/master/OperatingInstructions-parkrunPortable%20v1-3.pdf) and process some results before using it on a live parkrun; run directors should have access to the test system. 
5. Optional but recommended - Telnet to 192.168.2.1 and run `passwd`. This will set the root password for the device (not the _bushypark_ wireless key).


## Notes
* The procedure for installing OpenWRT on the MLWG2 comes from here:
https://drive.google.com/folderview?id=0B0CKglNyN0URflpRWFMyWUFQa1dsRUJldlpoZTAtNGlH
STdJY041NGd2ZmRfSDRhNkNOSkU&usp=drive_web
* If this goes wrong, sorry but we can’t offer phone support.
* If you want to muck around with stuff like root passwords, etc, take a look in the /tmp folder in the
repo; there’s heaps of UNIX goodness in there.


