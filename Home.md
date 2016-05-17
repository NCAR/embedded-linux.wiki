# ARMv5/armel Systems at NCAR EOL

These are the systems we are using. Boards with additional RAM and flash are available.

* [Eurotech Viper](http://www.eurotech.com/en/products/VIPER): ARMv5TE XScale PXA255, 400 MHz, 64 MB RAM, 32 MB of bootable flash, PCMCIA CompactFlash, PC104, no longer available for purchase
* [Eurotech Titan](http://www.eurotech.com/en/products/TITAN): ARMv5TE XScale PXA270, 520 MHz, 64 MB RAM, 32 MB of bootable flash, SD, PC104, I2C

## Debian 8 Linux on ARMv5 Systems

Debian provides a huge set of software packages in binary form for these _armel_ systems. Cross development tools are available from emdebian.org.  Many thanks to those communities!

_armel_: [Debian term for ARMv4 and v5 architectures](https://www.debian.org/ports/arm/), little-endian, without hardware floating point, with Embedded Application Binary Interface (EABI).

EABI provides improved floating point performance on these systems, about 5x faster than non-EABI compilations, such as Arcom Embedded Linux.

## Debian 8 for Titans, Vipers

Images of Debian 8 Linux are available in this git repository for installation on Vipers and Titans. These images include the following:
* Linux kernel 3.16, EABI, PREEMPT, with patches:
    * Titan: tested for V1 and V2 (fix for PC104 IRQ bug on V2 coming soon...)
    * Viper and Titan: improved PC104 interrupt performance 
    * Viper: adjusted CS3 timing in MSC1 PXA register for isp116x USB interface
    * Titan: adjusted CS1 timing in MSC0 PXA register for DM9000 ethernet on Titan v1
    * Titan: adjusted PC104 bus timing in MCIO PXA register
    * Titan: configure GPIO55 as AF0 output rather than AF2
    * Both: CONFIG_IOPORT_VIRT_BASE=0xf1000000 is added to PC104 ioport addresses in the range 0x0-0xfff
* Debian 8, many packages, including:
    * SysV init
    * busybox-static, bash
    * apt-get
    * ssh, rsync, curl, python 2.7
* pxaregs 1.14, for viewing and setting PXA registers

Support for the following peripherals either has not been configured in the kernel, or it has not been tested:
* video support is not compiled in the kernel
* no X11 libraries are installed
* no touchscreen support
* audio has not been tested
* images have not been tested on Titan-Lite or Viper-Lite boards

systemd can be installed from the the Debian repositories. However, in testing, it reported warnings related to the fact that /var and /usr are not available in the early stages of boot, and problems may arise that can be hard to trace. Therefore these images use SysV init instead of systemd.

## PC104 Idiosyncracies

### 100 Ohm Pulldown Often Required

My understanding of PC104 interrupts is that the CPU host should let the IRQ line float (AKA tri-state). The peripheral card drives it high on an interrupt, and then either drives it low after the interrupt is serviced, or lets it float, in which case a passive pull-down resistor (typically 1K Ohm) is present on the IRQ line to pull it to the low state.

However on Vipers and Titans, the CPU seems to be pulling the PC104 IRQ lines high, and unless the peripheral card actively pulls it low, we must install a 100 Ohm pull down resistor on the IRQ.  A 1K Ohm resistor is not sufficient to pull it down.

### PC104 IRQ Bug on V2 Titans
The I1_REG PC104 IRQ status register (physical address 0x12800000) is updated by the CPLD to indicate which PC104 IRQ is active. The mapping of bits in this register to the PC104 IRQs is documented as: 

| bit | 7 | 6 | 5 | 4 | 3 | 2 | 1 | 0 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| IRQ | 12 | 11 | 10 | 7 | 6 | 5 | 4 | 3 |

On a V1 Titan this register matches the documentation. 

On V2 Titans, the upper 3 bits in I1_REG are shifted: 

| bit | 7 | 6 | 5 | 4 | 3 | 2 | 1 | 0 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| IRQ | 11 | 10 |  | 7 | 6 | 5 | 4 | 3 |

Due to this bug or mis-wiring, PC104 IRQ 12 cannot be detected on a Titan V2. The multiplexed interrupt handler for GPIO17 is never invoked for IRQ 12.

I2_REG (0x11800000) has this mapping for IRQs 9, 14 and 15, and works as advertised on V1 and V2 (though I have only tested IRQs 14 and 15, not 9): 

| bit | 7 | 6 | 5 | 4 | 3 | 2 | 1 | 0 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| IRQ |  |  |  |  |  | 15 | 14 | 9 |

A boot message indicates whether you have a V1 or V2 Titan:
 * V1: Titan board version : V1I1, CPLD version : V2I1
 * V2: Titan board version : V2I1, CPLD version : V1I1

Or see /proc/cpuinfo:
 * V1: Revision        : 1121
 * V2: Revision        : 2111

## Manuals, Information
 See [Eurotech](http://www.eurotech.com).

## Boot Loader on ARMv5 Systems

These systems have a RedBoot boot loader, which can execute code from the 32 Mbyte on-board flash RAM, as well as load images over the network using TFTP and write them to the flash.

RedBoot cannot access the external CF or SD cards.  Therefore the portions of Linux that are needed for the initial stages of boot, such as the /boot, /lib and /bin directories, are written to the on-board flash. Once Linux has booted, it can access the external SD or CF cards, which hold the /var, /usr, /opt and /home directories.

Therefore installing Linux on these systems entails writing relatively small images to the on-board flash, and larger images to the SD or CF card.

## Images

The installation images are contained in this Git repository, in the images directory. 

The images which are written to the on-board flash have "root" in their names, followed by their creation date:
* viper_deb8_root_*.img.xz
* titan_deb8_root_*.img.xz

The images that are written to the external SD or CF cards have "ext" in their names:
* viper_deb8_ext_*.tar.xz
* titan_deb8_ext_*.tar.xz

## Setting up a TFTP Server
Setting up a TFTP server entails uncompressing and moving the flash "root" images to the tftp directory, typically /var/lib/tftpboot, configuring the xinetd services daemon to provide tftp, and opening the tftp port (67) in your server's firewall.  

An RPM for RedHat systems, **armel-images**, is available, which automates these steps.  

Currently, on a Debian server, you'll have to set things up manually. The images for the on-board flash must be uncompressed on the server, before they are uploaded to the Viper or Titan.

### Installing armel-images RPM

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

The SD slot on a Titan supports a Standard-Capacity (SDSC) card. High capacity (SDHC) or extended capacity (SDXC) cards are not supported.  The Viper uses a CF (compact flash). 

The SD or CF cards must be at least 512 Mbyte in size, which doesn't leave much space for additional packages, so a minimum of 1 Gbyte is recommended.

To write to the SD or CF, you need a system with a compatible slot or USB adapter, and which can format and write Linux file systems to the flash disks, and write to the disks with the tar command. 

The embedded-armel git repository contains scripts to do the above, and tar images to be written to the cards.  First clone the repository on the server system where you'll be writing the SD or CF cards:

    git clone https://github.com/ncareol/embedded-armel

## Console Connection

Connect a serial cable to the console port of the Titan or Viper, and run a terminal emulation program, such as minicom on the server system, at 115200 baud, N81.

Power up the Viper/Titan, then interrupt the boot with a ctrl-c within a second after seeing the "+" sign in the terminal window. You should see the RedBoot prompt:

    RedBoot>

## Installing Linux on a Titan

See [Installing Images on a Titan](https://github.com/ncareol/embedded-armel/wiki/Installing-Images-on-a-Titan)

## Installing Linux on a Viper

See [Installing Images on Viper](https://github.com/ncareol/embedded-armel/wiki/Installing-Images-on-a-Viper)

### Final Installation Steps

Once it has booted, login to the root account, password is ncareol. First, change the root password. Then create the ssh keys, and update the Debian packages.  The update and upgrade steps will take a long time, over 30 minutes total, so be patient.

    passwd
    dpkg-reconfigure openssh-server
    apt-get update
    apt-get upgrade

## Cross Development for ARMv5 Systems

Embdebian (embdebian.org) provides tool chains for cross-compiling C and C++ programs on a Debian build system.

See the docker directory for example docker files for cross development.  Currently these are a bit out-of-date but should have enough information to get started.

## Kernel Source

The modified kernel source is at github: https://github.com/ncareol/linux-stable-armel. That repository is a submodule of https://github.com/ncareol/embedded-armel.  To retrieve that submodule with embedded-armel, do a recursive clone:
 
    git clone --recursive https://github.com/ncareol/embedded-armel

The kernel directory contains the Titan and Viper kernel configs, build scripts, and the linux-stable-armel submodule.  The Titan and Viper kernels in the images are built from branch **branch-v3.16-eol1**.