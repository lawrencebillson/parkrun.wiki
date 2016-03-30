![Logo - featuring a cute sleepy looking koala](https://raw.githubusercontent.com/lawrencebillson/parkrun/master/www/parkrunlogo.jpg)
## What is it?
This project uses OpenWRT on a small wireless router (Kingston MLWG2) to process parkrun results.   My wife hated not being able to do parkrun results from her iPad at the cafe and bugged me into doing something. This is pretty much the minimum viable product. 

Here's a photo of one from Kingston:

![Kingston MLWG2](http://media.kingston.com/images/products/MLWG2_64GB_lr.jpg)

## What hardware does it support?
parkrunPortable has been tested with:
* Opticon OPN-3002 barcode scanner
* Junsd model JS-9006P stopwatch

## Can I do parkrun results on my iPad/iPhone/Android/Mac/Commodore 64/Windows 10 PC?
Yes, as long as it's got wifi and a web browser. Apple iPhones and iPads will need a better browser than Safari, but that's all pretty easy. 

## How do I use it?
Bronwyn Bell has written some great run director instructions here: [User Instructions](https://github.com/lawrencebillson/parkrun/raw/master/OperatingInstructions-parkrunPortable%20v1-3.pdf)

## Who uses these?
There are at least 5 'in the wild' that I know about. There's a list [here.](https://github.com/lawrencebillson/parkrun/wiki/The-Wall-of-Shame)

## How do I get one?
You've got two options - you can mail me a Kingston [MLWG2](http://support.kingston.com/en/support/technical/products?&model=mlwg2) (or put my address down when you order one) plus the postage to your place from Perth, Western Australia. As long as you've transferred me enough for the postage you should get it within a week or two of the MLWG2 getting to me. 

If you want to have a go and you've got the appropriate skills, take a crack with what's in the repo. I can't really offer remote support. Instructions are [here.](https://github.com/lawrencebillson/parkrun/raw/master/parkrunPortableInstallationInstructions.pdf)

## Can you sell me one?
Maybe, but I'm worried about warranty implications of doing this. There are half a dozen of these things being used every week in Australia. They work. I'm just worried that I won't be able to provide the level of support that would go along with a more traditional 'goods in exchange for cash' transaction. 

## Can I use the MLWG2 for all of those great features I see on the Kingston website?
Not really. It's pretty much a parkrunPortable appliance when the installer has finished with it.

## Can I use a Kingston MLWG3? Some other device?
When the MLWG2 goes end-of life, I'll update the software to run on some other device. Because it requires a custom kernel module, it's much easier if we all stick to similar hardware.

The Opticon barcode scanner's kernel module was removed from OpenWRT for some unknown reason. It's relatively straight forward to cross-compile a Linux kernel and create a package for the driver. It's just not the sort of thing a muggle would consider doing. 

## I hack Linux Kernels all day - What could go wrong?
The MLWG2 was chosen, in part, because it has enough flash space. Many OpenWRT compatible devices won't have enough flash. 

Also, it's kind of tricky. There are some notes in the /tmp of the repo that remind me how to do it. 

## Can I just run it on my Linux computer?
Sure; this was originally developed on a BeagleBone.  You'll either need to use it from the command line, or figure out a way of getting the CGIs to run. The kernel modules you'll need are pl2303 and opticon. Most Linux distributions have those installed. If you plug the barcode scanner and it shows up in 'dmesg', you're most of the way there. 

## Why is the code written in a mix of Bourne, Perl & Python?
It's a minimum viable product. I've been very lazy with my coding - note the lack of error handling, logging, exceptions, etc. 

## Can I help?
If you're interested in taking over support let me know. I'm happy to do little bits and pieces on it, but as you can probably tell, I'm not really a programmer. 

## License and credits
parkrunPortable is free software - go nuts. It's based on some excellent work by:
* The OpenWRT crew - great work! License details here: [OpenWRT License Page](https://wiki.openwrt.org/about/license)
* Fazal Majid for his cs1504 script - this is used to download the barcodes
* The parkrun crew for the logo that I hastily remixed for local conditions (added a koala)
 