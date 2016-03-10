## ARMv5/armel Data Systems at NCAR EOL
_armel_: [Debian Linux name for ARMv4 and v5 architectures](https://www.debian.org/ports/arm/), without hardware floating point, with EABI (improved software floating point)

* [Eurotech Viper](http://www.eurotech.com/en/products/VIPER): ARMv5TE XScale PXA255, 400 MHz, 64 MB RAM, 32 MB of bootable flash, PCMCIA CompactFlash, PC104, no longer available for purchase
* [Eurotech Titan](http://www.eurotech.com/en/products/TITAN): ARMv5TE XScale PXA270, 520 MHz, 64 MB RAM, 32 MB of bootable flash, mini SD, PC104, I2C

## Manuals, Information

## Installation of Images
### Titan
The following assumes tftpboot is setup on a server (192.168.0.10) that is reachable from the Titan, and the image is installed in the tftpboot directory. (more info to come)...

With a terminal emulation program (minicom, hyperterm) connected to the Titan console (115200N81), boot the titan and interrupt the boot with ctrl-C to get the RedBoot prompt:

    ip_address -l 192.168.0.64 -h 192.168.0.10
    load -r -b %{FREEMEMLO} titan_deb8_root_20160308.img          
    # load takes about a minute
    fis write -f 0x40000 -l 0x01FA0000 -b %{FREEMEMLO}
    reset

### Installation Instructions

Once it has booted, login to the root account, password is ncareol. First, change the root password. Then create the ssh keys, and update the Debian packages:

    passwd
    dpkg-reconfigure openssh-server
    apt-get update
    apt-get upgrade



### Customization

