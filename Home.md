## ARMv5/armel Data Systems at NCAR EOL
_armel_: [Debian Linux name for ARMv4 and v5 architectures](https://www.debian.org/ports/arm/), without hardware floating point, with Embedded Application Binary Interface (EABI).

The primary advantage of the EABI is improved floating point performance.

* [Eurotech Viper](http://www.eurotech.com/en/products/VIPER): ARMv5TE XScale PXA255, 400 MHz, 64 MB RAM, 32 MB of bootable flash, PCMCIA CompactFlash, PC104, no longer available for purchase
* [Eurotech Titan](http://www.eurotech.com/en/products/TITAN): ARMv5TE XScale PXA270, 520 MHz, 64 MB RAM, 32 MB of bootable flash, mini SD, PC104, I2C

## Manuals, Information

## Installation of Linux Images to ARMv5 Systems

After power-on, these systems run a boot loader, called RedBoot.  If a ctrl-c is not entered on the console for the first several seconds, then RedBoot will boot up Linux.

In order to update the Linux images on the flash of these systems, you must interrupt the boot by entering ctrl-C within a few seconds of seeing the "+" sign on the console, so that you get the RedBoot prompt:

    RedBoot>

Then you can use RedBoot to fetch images over a network link, via the  TFTP/BOOTP protocol, and write them to the on-board flash.  

An RPM is available for RedHat systems, which contains the images and the BOOTP configuration to install the images on the ARMv5 systems.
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

### Titan

See [Installing Images on Titan](https://github.com/ncareol/embedded-armel/wiki/Installing-Images-on-Titan)

### Installation Instructions

Once it has booted, login to the root account, password is ncareol. First, change the root password. Then create the ssh keys, and update the Debian packages:

    passwd
    dpkg-reconfigure openssh-server
    apt-get update
    apt-get upgrade

### Customization

