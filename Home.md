# ARMv5/armel Systems at NCAR EOL

* [Eurotech Viper](http://www.eurotech.com/en/products/VIPER): ARMv5TE XScale PXA255, 400 MHz, 64 MB RAM, 32 MB of bootable flash, PCMCIA CompactFlash, PC104, no longer available for purchase
* [Eurotech Titan](http://www.eurotech.com/en/products/TITAN): ARMv5TE XScale PXA270, 520 MHz, 64 MB RAM, 32 MB of bootable flash, SD, PC104, I2C

## Debian 8 Linux on ARMv5 Systems

Debian provides a full Linux distribution in binary form for these _armel_ systems. Cross development tools are available from emdebian.org.  Many thanks to those communities!

_armel_: [Debian name for ARMv4 and v5 architectures](https://www.debian.org/ports/arm/), without hardware floating point, with Embedded Application Binary Interface (EABI).

EABI provides improved floating point performance (about 5x) relative to non-EABI compilations, such as Arcom Embedded Linux.

Images of Debian 8 Linux are available on this git repository for installation on Vipers and Titans. These images include the following:
* Linux kernel 3.16, EABI, PREEMPT, with patches:
    * Titan: tested for version 1, but not 2 (yet)
    * improved PC104 interrupt performance on Viper and Titan
    * Viper: adjusted CS3 timing in MSC1 PXA register for isp116x USB interface
    * Titan: adjusted CS1 timing in MDC0 PXA register for DM9000 ethernet on Titan v1
    * Titan: adjusted PC104 bus timing in MCIO PXA register
    * Titan: configure GPIO55 as AF0 output rather than AF2
* SysV init
* busybox-static 1.22
* bash 4.3
* python 2.7
* pxaregs 1.14, for viewing and setting PXA registers

Support for the following peripherals either has not been configured in the kernel, or it has not been tested:
* video support is not compiled in the kernel
* no X11 libraries are installed
* no touchscreen support
* audio has not been tested
* images have not been tested on Titan-Lite or Viper-Lite boards

systemd can be installed from the the Debian repositories. However, in testing, it reported warnings related to the fact that /var and /usr are not available in the early stages of boot, and problems may arise that can be hard to trace. Therefore these images use SysV init instead of systemd.

## Manuals, Information
 See [Eurotech](http://www.eurotech.com).

## Boot Loader on ARMv5 Systems

These systems have a RedBoot boot loader, to execute code from the 32 Mbyte on-board flash RAM of these systems, as well as load images over the network using BOOTP and write them to the flash.

RedBoot cannot access the external CF of SD cards.  Therefore the portions of Linux that are needed for the initial stages of bootup, such as the /boot, /lib and /bin directories, must written to the on-board flash. Once Linux has booted, it can access the external SD or CF cards, which hold the /var, /usr, /opt and /home directories.

Therefore installing Linux on these systems entails writing relatively small images to the on-board flash, and larger images to the SD or CF card.

## Setting up a BOOTP Server

The Linux images are contained in this Git repository, in the images directory. 

Setting up a BOOTP server entails moving the flash images to the bootp directory, typically /var/lib/tftpboot, configuring BOOTP to run from xinetd and opening the bootp port (67) in your server's firewall.

If you have a RedHat server, an RPM, **armel-images** is available, which automates these steps.  Currently, on a Debian server, you'll have to set things up manually.

### Intalling armel-images RPM

First setup the NCAR EOL RPM repository, so that the armel-images package can be installed:

On RHEL/CentOS/Scientific Linux:

    sudo rpm -ihv \
    http://www.eol.ucar.edu/software/rpms/eol-repo-epel-1-3.noarch.rpm

On Fedora:

    sudo rpm -ihv \
    http://www.eol.ucar.edu/software/rpms/eol-repo-fedora-1-3.noarch.rpm

Then install the RPM:

On RHEL/CentOS/Scientific Linux:

    sudo yum install armel-images

On Fedora:

    sudo dnf install armel-images

View images on the server:

    ls /var/lib/tftpboot

## Preparations for Writing external SD or CF Cards

The SD slot on a Titan supports a Standard-Capacity (SDSC) card. High capacity (SDHC) or extended capacity (SDXC) cards are not supported.  The Viper uses a CF (compact flash). The SD or CF cards should have at least 1 Gbyte capacity.

To write to the SD or CF, you need a system with a compatible slot or USB adapter, and which can format and write Linux file systems to the flash disks, and write to the disks with the tar command. 

The embedded-armel git repository contains scripts to do the above, and tar images to be written to the cards.  First clone the repository on the server system with access to the SD or CF cards:

    git clone https://github.com/ncareol/embedded-armel

## Setup for Using RedBoot to Write Images to On-board Flash

Connect a serial cable to the console port of the Titan or Viper, and run a terminal emulation program, such as minicom on the server system, at 115200 baud, N81.

To update the Linux images on the flash of these systems, power it on, then interrupt the boot with a ctrl-c on the console within a second after seeing the "+" sign on the console. You should see the RedBoot prompt:

    RedBoot>

## Installing Linux on a Titan

See [Installing Images on a Titan](https://github.com/ncareol/embedded-armel/wiki/Installing-Images-on-a-Titan)

## Installing Linux on a Viper

See [Installing Images on Viper](https://github.com/ncareol/embedded-armel/wiki/Installing-Images-on-a-Viper)

### Final Installation Steps

Once it has booted, login to the root account, password is ncareol. First, change the root password. Then create the ssh keys, and update the Debian packages.  The update and upgrade steps will take a long time, be patient.

    passwd
    dpkg-reconfigure openssh-server
    apt-get update
    apt-get upgrade

## Cross Development for ARMv5 Systems

Embdebian (embdebian.org) provides tool chains for cross-compiling C and C++ programs from a Debian server.

See the docker directory for example docker files for cross development.
