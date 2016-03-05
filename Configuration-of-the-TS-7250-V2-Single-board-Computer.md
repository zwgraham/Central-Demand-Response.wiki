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
In order to boot the board to a usable state, an OS image needs to be mountable. This is done either by permanent hardware (eMMC flash chips) or by removable storage (micro SD Card). The default jumper position will boot from micro SD card. Without further configuration computer will boot into an initial ramdisk running busybox/linux. This OS image contains all of the Technologic-Systems-provided utilities to interact with the TS-7250-V2 hardware. However, its main function is to bootstrap a full-fledged OS image; such as, Debian GNU/Linux, which is also conveniently provided by the vendor. The computer will acquire an IP address through DHCP if connected to a LAN via ethernet. 

You may access the TS-7250-V2 either via serial console or by Telnet.
[Further Information](http://wiki.embeddedarm.com/wiki/TS-7250-V2#Getting_Started)

## Installing the micro SD card
The following images and captions describe how to install the micro SD card in it's slot.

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
Debian Wheezy is provided on a micro SD card, or boards with soldered eMMC flash storage. From the initial RAM disk/initial RAM filesystem (initrd), you can boot to Debian by pressing `ctrl+d` or running the `exit` command. Reboot to get back to the initrd. Booting directly to Debian can be made a permanent option at a later step.

When first connecting to Debian, the root password is empty, just enter 'root' for the user name and you should not be prompted for a password.

## Configuring Networking
If this is a fresh install and you do not have access to the serial console (for whatever reason), you will need to preconfigure networking for Debian. This can be done from the busybox/linux initrd or on a full-sized computer with the SD card in a card reader slot.

From Debian information about the network configuration is located by running

    $ man 5 interfaces

or you can visit the Debian documentation [online](https://www.debian.org/doc/manuals/debian-handbook/sect.network-config.en.html)

The following paragraphs describe configuration steps that should be taken before permanently setting the TS-7250-V2 to always boot into Debian. The two following subsections describe two methods for editing the necessary config files.

Technologic Systems ships TS-7250-V2 computers with either one or two network interfaces, default configuration handles two network interfaces. If your board has one network interface you should to modify the file `/ts/config` to tell initrd that you only have one physical Ethernet port. This will instruct the operating system to present you with one Ethernet interface, eth0, instead of two (eth0.1 and eth0.2)

Append `CFG_2ETH="2"` to the `/ts/config` file. The end of the file should now look like this:

    ## These boards include an onboard switch with 2 external ports.  By default
    ## the switch will detect if it is on a known baseboard that supports the second
    ## ethernet switch port, and set up VLAN rules to define eth0.1 and eth0.2.  The
    ## other option is to configure the switch to pass through the packets to eth0
    ## regarless of port.
    ## 2 Disable VLAN and pass through to eth0
    ## 1 Enable VLAN on all baseboards
    ## 0 Enable VLAN on supported baseboards (Default)
    #CFG_2ETH="1"
    CFG_2ETH="2"

The Debian network configuration file is `/etc/network/interfaces`, below is a sample configuration which sets up a single-homed (one ethernet port) TS-7250-V2 for automatically acquiring a DHCP address

    # Used by ifup(8) and ifdown(8). See the interfaces(5) manpage or
    # /usr/share/doc/ifupdown/examples for more information.

    # We always want the loopback interface.
    #
    auto lo
    iface lo inet loopback
    
    auto eth0
    iface eth0 inet dhcp

If you are running a board with two Ethernet interfaces (dual-homed), you'll want to configure both in `/etc/network/interfaces`. The following configuration example sets one Ethernet port to use DHCP and the other to have a static IP address:

    # Used by ifup(8) and ifdown(8). See the interfaces(5) manpage or
    # /usr/share/doc/ifupdown/examples for more information.
    
    # We always want the loopback interface.
    #
    auto lo
    iface lo inet loopback
    
    auto eth0.1
    iface eth0.1 inet dhcp
    
    auto eth0.2
    iface eth0.2 inet static
    address 10.0.0.2
    netmask 255.255.255.0

For more specifics regarding configuring network interfaces in Debian see the aforementioned manuals.

### Configuration via console
First boot the TS-7250-V2 to the initrd. If connected to the serial console before booting the TS-7250-V2, you will see text similar to the following:

    Welcome to minicom 2.7
    
    OPTIONS: I18n 
    Compiled on Aug 17 2014, 17:46:40.
    Port /dev/ttyUSB0, 16:45:37
    
    Press CTRL-A Z for help on special keys
    >> TS-BOOTROM - built Apr 24 2014 11:38:03
    >> Copyright (c) 2014, Technologic Systems
    .
    .
    Uncompressing Linux... done, booting the kernel.
    Booted to SD in 0.98s
    Initramfs Web Interface: http://ts7250-xxxxxx.local
    # 

The pound symbol (#) on the first command prompt line indicates that you are logged in as the root user. The initrd comes with two editors installed vim-basic and nano. If you are unfamiliar with either of these two editors, you are encouraged to configure Debian networking as described in the next subsection "Configuration by mounting mciro SD Card to workstation."

### Configuration by mounting micro SD Card to workstation

## Set initrd to boot Debian
Along with the physical settings jumpers, Technologic Systems provides what are referred to a "soft jumpers" which are used for behavioral configuration ([Manual](http://wiki.embeddedarm.com/wiki/TS-7250-V2#Initrd_.2F_Busybox)). As noted in the TS-7250-V2 manual, these jumpers are configurable using the provided tshwctl command. As noted in the provided link, to have the TS-7250-V2 boot directly into Debian installed on the SD card set the 'JP1' soft jumper with the following command:

    # tshwctl --setjp=1
 
If you wish to revert to the bare bones init    # tshwctl --removejp=1

# Debian Configuration
## Network Configuration
man 5 interfaces
### Working behind a proxy server
http_proxy, https_proxy, ftp_proxy
## Configure time
SECTION IS NOT CORRECT ------ ALSO INQUIRE ABOUT Local NTP Daemons on campus
When starting with a fresh Debian image, setting the time is not as simple as telling the TS-7250-V2 to use network time protocol (NTP) because the time difference is TOO LARGE. You will need to manually set the time and then store it to the hardware real time clock (RTC) .

IMPORTANT: Setting the appropriate time and properly configuring the RTC is imperative! If the time is not properly configured, you will run into hard-to-debug errors. EX1: Make is dependent on appropriate timekeeping across all development machines. EX2: python-virtualenv does not operate cleanly with inaccurate time.

### First: Configure System Time to UTC
System time can be manually set using the date utility from a root comand prompt. We'll run the `date` command two different times to set the date and the time. Since the default timezone is UTC, we'll set the time using that zone.

    # date --set 2015-08-30 //August 30, 2015
    # date --set 21:20:00 // 9:20 pm

To change your timezone, as root run `dpkg-reconfigure tzdata` and follow the instructions

To ensure more precise timekeeping NTP is used
    # ntpdate 0.us.pool.ntp.org



### Second: Do better by updating with NTP
### Second: Write time to hardware RTC

##Configure Users
### Setting Root User's Password
Now that most of the basic settings have been configured, it's a good time to configure users and passwords. 
First set the root password, as root run the `passwd` command and follow the instructions. DOCUMENT THIS PASSWORD IN A SECURE MANNER.
### Adding a non-privileged user and password
Once the root password is set should go ahead and create a non-privleged user. This can be done by running the `adduser` command from a root command prompt. Follow the instructions, which should also include setting a password for this user. The author users 'dfr' as the unprivleged user.
##Update the installed packages
Unfortunately if you just try to run `apt-get update` you will run into problems with missing GPG keys

    # apt-get update
    Hit http://ftp.us.debian.org wheezy Release.gpg
    Hit http://ftp.us.debian.org wheezy Release
    Hit http://ftp.us.debian.org wheezy/main Sources             
    Hit http://ftp.us.debian.org wheezy/non-free Sources                           
    Hit http://ftp.us.debian.org wheezy/main armel Packages                        
    Hit http://ftp.us.debian.org wheezy/non-free armel Packages                    
    Hit http://ftp.us.debian.org wheezy/main Translation-en                        
    Hit http://ftp.us.debian.org wheezy/non-free Translation-en                    
    Hit http://security.debian.org wheezy/updates Release.gpg                      
    Hit http://security.debian.org wheezy/updates Release    
    Hit http://security.debian.org wheezy/updates/main Sources
    Hit http://security.debian.org wheezy/updates/main armel Packages
    Hit http://security.debian.org wheezy/updates/main Translation-en
    Reading package lists... Done                                                  
    W: There is no public key available for the following key IDs:
    7638D0442B90D010
    W: There is no public key available for the following key IDs:
    9D6D8F6BC857C906

### Import Debian Software Repo GPG keys
For some reason those missing keys are from Debian 8 (Jessie) and can be obtained easily. Copy and paste the Key IDs into the following example commands:

    # gpg --recv-keys <PGP-key-ID>
    # gpg -a --export <PGP-key-ID> | apt-key add -

`<PGP-key-ID>` can be the last 8 characters of the ID of the key that is being imported.

#### Example Using the keys from parent section
    
    # gpg --recv-keys 2b90d010
    gpg: requesting key 2B90D010 from hkp server keys.gnupg.net
    gpg: key 2B90D010: public key "Debian Archive Automatic Signing Key (8/jessie) <ftpmaster@debian.org>" imported
    gpg: no ultimately trusted keys found
    gpg: Total number processed: 1
    gpg:               imported: 1  (RSA: 1)
    # gpg --recv-keys C857C906
    gpg: requesting key C857C906 from hkp server keys.gnupg.net
    gpg: key C857C906: public key "Debian Security Archive Automatic Signing Key (8/jessie) <ftpmaster@debian.org>" imported
    gpg: no ultimately trusted keys found
    gpg: Total number processed: 1
    gpg:               imported: 1  (RSA: 1)
    # gpg -a --export 2b90d010 |apt-key add - 
    OK
    # gpg -a --export C857C906 |apt-key add -
    OK
    # apt-get update
    Hit http://security.debian.org wheezy/updates Release.gpg 
    Hit http://security.debian.org wheezy/updates Release     
    Hit http://security.debian.org wheezy/updates/main Sources 
    Hit http://security.debian.org wheezy/updates/main armel Packages            
    Hit http://security.debian.org wheezy/updates/main Translation-en            
    Hit http://ftp.us.debian.org wheezy Release.gpg                              
    Hit http://ftp.us.debian.org wheezy Release
    Hit http://ftp.us.debian.org wheezy/main Sources
    Hit http://ftp.us.debian.org wheezy/non-free Sources
    Hit http://ftp.us.debian.org wheezy/main armel Packages
    Hit http://ftp.us.debian.org wheezy/non-free armel Packages
    Hit http://ftp.us.debian.org wheezy/main Translation-en
    Hit http://ftp.us.debian.org wheezy/non-free Translation-en
    Reading package lists... Done                                                   

### Update software
The `apt-get update` command only updates the repository datases, you need to run `apt-get upgrade` to actually update installed software.

    # apt-get upgrade
    The following packages will be upgraded:
        <snip>
    125 upgraded, 0 newly installed, 0 to remove and 0 not upgraded.
    Need to get 79.8 MB of archives.
    After this operation, 2665 kB disk space will be freed.
    Do you want to continue [Y/n]? 

Follow the prompt and press `Y<enter>` to continue with the update.
### Disable default services
General formula for service `xyz` (`xyz` is the name as found in `/etc/init.d/xyz`)
    # service xyz stop
    [....] Stopping xyz daemon.... ok 
    # update-rc.d xyz disable
Note: some packages are also configured in /ts/config, play things safe and disable them in both locations
### apache2 httpd
There is also an http server embedded in the initrd, disable in /ts/config and as Debian daemon
### telnet/inetd
Telnet is enabled on initrd and enabled by default on the debian image (port 2323), disable in /ts/config and through the Debian-specific inetd configuration manager:

     # update-inetd --disable telnet

### avahi
Diable in daemon config and /ts/config
### NFS (Useful for development)
Disable in daemon config and /ts/config
### X11-common/startx

## Enable/Configuring Other Services
### Hostname
edit /etc/hostname and /etc/hosts
### lockdown xuarts on network
In /ts/config you can bind the xuartctl daemon to only listen to localhost

     CFG_XUARGS="--bind 127.0.0.1 --irq=100hz"

### Secure Shell (ssh)
Disable root user login
upload your ssh key
### NTP 
Edit ntp.conf to contain the following in order to join the US NTP zone.

    server 0.us.pool.ntp.org iburst dynamic
    server 1.us.pool.ntp.org iburst dynamic
    server 2.us.pool.ntp.org iburst dynamic
    server 3.us.pool.ntp.org iburst dynamic

Enable ntp daemon

### DNS Configuration (UCSC)
As documented on the UCSC Intranet, the following configuration should be used in `/etc/resolv/conf`

    domain soe.ucsc.edu
    search soe.ucsc.edu ucsc.edu
    nameserver 128.114.48.21
    nameserver 128.114.48.22
    nameserver 128.114.48.23

### Hostname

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