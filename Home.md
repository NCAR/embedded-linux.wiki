# ARMv5/armel Systems at NCAR EOL
_armel_: [Debian Linux name for ARMv4 and v5 architectures](https://www.debian.org/ports/arm/), without hardware floating point, with Embedded Application Binary Interface (EABI).

The primary advantage of the EABI is improved floating point performance.

* [Eurotech Viper](http://www.eurotech.com/en/products/VIPER): ARMv5TE XScale PXA255, 400 MHz, 64 MB RAM, 32 MB of bootable flash, PCMCIA CompactFlash, PC104, no longer available for purchase
* [Eurotech Titan](http://www.eurotech.com/en/products/TITAN): ARMv5TE XScale PXA270, 520 MHz, 64 MB RAM, 32 MB of bootable flash, SD, PC104, I2C

## Manuals, Information

## Installation of Linux Images to ARMv5 Systems

After power-on, these systems first run a boot loader, called RedBoot.  If a ctrl-c is not entered on the console for the first several seconds, then RedBoot will boot up Linux.

In order to update the Linux images on the flash of these systems, you must interrupt the boot by entering ctrl-c within a few seconds of seeing the "+" sign on the console, so that you get the RedBoot prompt:

    RedBoot>

With RedBoot you can fetch images over a network link, via the  TFTP/BOOTP protocol, and write them to the on-board flash.  

An RPM is available for RedHat systems, containing the images and the BOOTP configuration to install the images on the ARMv5 systems.
### Setup of RedHat Server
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

Check installed images:

    ls /var/lib/tftboot

## Preparations for Writing external SD/CF Cards

The SD slot on a Titan supports a Standard-Capacity (SDSC) card. High capacity (SDHC) or extended capacity (SDXC) cards are not supported.

In order to format and write to an SD for a Titan, or a CF (compact flash) for a Viper, you need a system with a compatible slot or USB adaptor, and which can format and write Linux file systems to the disks, and write to the disks with the tar command. 

The embedded-armel git repository contains scripts to do the above, and tar images to be written to the cards.  So, first clone the repository on the system with direct access to the SD or CF cards:

    git clone https://github.com/ncareol/embedded-armel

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

