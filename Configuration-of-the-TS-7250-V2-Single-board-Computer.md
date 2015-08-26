# Purpose
The purpose of this document is to list out all steps necessary to configure a TS-7250-V2 PC/104 form factor single board computers. Technologic Systems, the manufacturer, ships the TS-7250-V2 with a Debian GNU/Linux (Wheezy) image. While the default software configuration shortens the learning curve for using these computers, they are unnecessary for our use-case. The reader is expected to have basic working knowledge of GNU/Linux, especially familiarity using a terminal. Instructions will assume the reader is working from a GNU/Linux workstation, but working from OS X or Windows is also possible.

# Nomenclature for shell commands
Just like with a real command shell, this article identifies running root commands with a pound-sign (#) and unprivileged commands with a dollar-sign ($).

Example privileged command:

    # /sbin/shutdown --poweroff now

Example unprivileged command:

    $ man 5 interfaces



# Resources
The following resources were used for writing this page:

1. [TS-7250-V2 Product Page](https://www.embeddedarm.com/products/board-detail.php?product=TS-7250-V2)
1. [TS-7250-V2 Manual](http://wiki.embeddedarm.com/wiki/TS-7250-V2)
1. [TS-7250-V2 FTP Repository](ftp://ftp.embeddedarm.com/ts-arm-sbc/ts-7250-v2-linux)
1. [Technologic Systems Marvell PXA16x Processor Linux Kernel Source](https://github.com/embeddedarm/linux-3.14-pxa16x)

# As-shipped hardware configuration
Show picture of top and bottom of board and factory set jumpers

# Initial Start-up
If powered on as is, the computer will boot into an initial ramdisk running busybox/linux. This OS image contains all of the Technologic-Systems-provided utilities to interact with the TS-7250-V2 hardware. However, its main function is to bootstrap a full-fledged OS image; such as, Debian GNU/Linux, which is also conveniently provided by the vendor. The computer will acquire an IP address through DHCP if connected to a LAN via ethernet. 

You may access the TS-7250-V2 either via serial console or by Telnet.
[Further Information](http://wiki.embeddedarm.com/wiki/TS-7250-V2#Getting_Started)

## Serial Console
The serial console can either be accessed via RS-232 on the DB-9 port on the TS-7250-V2 or via CDC-ACM on the micro USB port also located on the board. The console device is selected by jumper JP2 on the board. If JP2 is on, the console accessible on the DB-9 connector and if JP2 is off, the console is accessible on the micro USB connector. 
* [Jumper Information](http://wiki.embeddedarm.com/wiki/TS-7250-V2#Jumpers)
* [Serial Console Information](http://wiki.embeddedarm.com/wiki/TS-7250-V2#Option_2:_Serial_Console)

The console runs with the following configuration:
* 115200 baud
* 8 data bits
* no parity
* 1 stop bit
* no flow control

## Telnet
The author would like to encourage the reader to not use Telnet and to heed the later instructions on how to disable it. Telnet is insecure, but can be convenient in some cases, however it is prudent to use more secure replacements (Open Secure SHell - ssh).
* [Caveat Emptor](http://wiki.embeddedarm.com/wiki/TS-7250-V2#Option_1:_Telnet)

# Installing into the case
## connecting COM2
## connecting GPIO to COM3
## NOTE regarding use of straight through vs null modem DB9 cables

# Booting Debian
Debian Wheezy is provided on a micro SD card, or boards with soldered eMMC flash storage.

## Installing the micro SD card
The following images and captions describe how to install the micro SD card in it's slot.

## Configuring Debian Networking from busybox/linux
If this is a fresh install and you do not have access to the serial console (for whatever reason), you will need to preconfigure networking for Debian. This can be done from the busybox/linux initrd or on a full-sized computer with the SD card in a card reader slot.


## Set initrd to boot Debian
Along with the physical settings jumpers, Technologic Systems provides what are referred to a "soft jumpers" which are used for behavioral configuration (provide link to soft jumper stuff). As noted in the TS-7250-V2 manual, these jumpers are configurable using the provided tshwctl command. As noted in the provided link, to have the TS-7250-V2 boot directly into Debian installed on the SD card set the XXXXX soft jumper with the following command.

# Debian Configuration
## Network Configuration
man 5 interfaces
### Working behind a proxy server
http_proxy, https_proxy, ftp_proxy
## Configure time
When starting with a fresh Debian image, setting the time is not as simple as telling the TS-7250-V2 to use network time protocol (NTP) because the time difference is TOO LARGE. You will need to manually set the time and then store it to the hardware real time clock (RTC) .
### Write time to hardware RTC

#Configure Users
## Setting Root User's Password
Now that most of the basic settings have been configured, it's a good time to configure users and passwords. First set the root password.
## Adding a non-privileged user and password
Once the root password is set
#Update the installed packages
## Import Debian Software Repo GPG keys
## Update software
## Disable default services
### apache2
### telnet/inetd
### avahi
### NFS?
## Enable Other Services
### Secure Shell (ssh)
Disable root user login
upload your ssh key
### other

# Backing up and restoring micro sd card images


# Compiling the Linux Kernel and needed drivers

## Write the kernel to the SD Card

# Control of GPIO
## Download evgpioctl source
## Compile
## Install and set permissions
suid

# Running our python software
## setup virtualenv
## run software
## starting the software at boot