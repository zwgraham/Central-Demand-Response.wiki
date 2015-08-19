# Purpose
The purpose of this document is to list out all steps necessary to configure a TS-7250-V2 PC/104 form factor single board computers. Technologic Systems, the manufacturer, ships the TS-7250-V2 with a Debian GNU/Linux (Wheezy) image. While the default software configuration shortens the learning curve for using these computers, they are unnecessary for our use-case. The reader is expected to have basic working knowledge of GNU/Linux, especially familiarity using a terminal. Instructions will assume the reader is working from a GNU/Linux workstation, but working from OS X or Windows is also possible.

# Resources
The following resources were used for writing this page:
* [TS-7250-V2 Product Page](https://www.embeddedarm.com/products/board-detail.php?product=TS-7250-V2)
* [TS-7250-V2 Manual](http://wiki.embeddedarm.com/wiki/TS-7250-V2)
* [TS-7250-V2 FTP Repository](ftp://ftp.embeddedarm.com/ts-arm-sbc/ts-7250-v2-linux)
* [Technologic Systems Marvell PXA16x Processor Linux Kernel Source](https://github.com/embeddedarm/linux-3.14-pxa16x)

# As-shipped hardware configuration
Show picture of top and bottom of board and factory set jumpers

# Initial Start-up

# Installing into the case
## connecting COM2
## connecting GPIO to COM3
## NOTE regarding use of straight through vs null modem DB9 cables

# Booting to Debian
configure jumper

# Debian Configuration
## Ethernet configuration
## Configure time
## Write time to hardware RTC
## Import Debian GPG keys
## Setting Root User's Password
## Adding a non-privileged user and password

## Update software
### Working with a campus proxy server

## Disable default services
### apache2
### telnet
### avahi
### NFS

## Enable Other Services
### Secure Shell (ssh)
Disable root user login
upload your ssh key
### other

# Backing up and restoring micro sd card images


# Compiling the Linux Kernel and needed drivers

## Write the kernel to the SD Card


# Running our python software
## setup virtualenv
## run software
## starting the software at boot