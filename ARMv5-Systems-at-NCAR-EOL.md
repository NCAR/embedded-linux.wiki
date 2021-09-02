These ARMv5 systems are used for data acquisition. They are no longer available from [Eurotech](http://www.eurotech.com).

* Viper: ARMv5TE XScale PXA255, 400 MHz, 64 MB RAM, 32 MB of bootable flash, PCMCIA CompactFlash, PC104
* Titan: ARMv5TE XScale PXA270, 520 MHz, 64 MB RAM, 32 MB of bootable flash, SD, PC104, I2C
* Vulcan: ARMv5TE XScale IPX425, 533 MHz, 64 MB RAM, 32 MB bootable flash, CF, PC104, big-endian. Since it is running big-endian, it cannot run Debian armel. We run an old version of Arcom Embedded Linux on these systems.

## Manuals, Information
See [Eurotech](http://www.eurotech.com).

## Debian 8 Linux on ARMv5 Systems

_armel_: [Debian term for ARMv4 and v5 architectures](https://www.debian.org/ports/arm/), little-endian, without hardware floating point, with Embedded Application Binary Interface (EABI).

[Debian](https://www.debian.org) provides a huge set of software packages in source and binary form for _armel_. Cross development tools are available from [emdebian.org](https://emdebian.org).  Many thanks to those communities!

EABI provides improved floating point performance, about 5x faster on these systems than non-EABI compilations, such as Arcom Embedded Linux.

Images of Debian 8 Linux are available at https://github.com/ncareol/embedded-linux/tree/master/armel/images  for installation on Vipers and Titans. These images include the following:
* Linux kernel 3.16, EABI, PREEMPT, with patches:
    * Viper and Titan: improved PC104 interrupt performance
    * Titan V2: fix for [PC104 IRQ mapping bug](#pc104-irq-mapping-on-titans)
    * Titan: [PC104 interrupt watchdog](#pc104-interrupt-watchdog)
    * Viper: adjusted CS3 timing in MSC1 PXA register for isp116x USB interface
    * Titan: adjusted CS1 timing in MSC0 PXA register for DM9000 ethernet on Titan v1
    * Titan: adjusted PC104 bus timing in MCIO PXA register
    * Titan: setup [GPIO55 as AF0 output rather than AF2](ftp://ftp.eurotech-ltd.co.uk/TITAN/AEL_4i5/PN149-TITAN%20PC104%20fix%20for%20AEL%20v4i5.pdf)
    * Titan,Viper: working I2C real-time clocks 
* Debian 8, including:
    * SysV init, udev
    * busybox-static, bash
    * apt-get
    * ssh, rsync, curl, python 2.7
* pxaregs, for viewing and setting PXA registers
 
Support for the following peripherals has not been configured in the kernel, or it has not been tested:
* video support is not compiled in the kernel, and no X11 software packages are installed
* no touchscreen support
* audio has not been tested
* images have not been tested on Titan-Lite or Viper-Lite boards

systemd can be installed from the the Debian repositories. However, in testing, it reported warnings related to the fact that /var and /usr are not available in the early stages of boot, and problems may arise that can be hard to trace. Therefore these images use SysV init instead of systemd.

## Boot Loader on Titan, Viper

These systems use a RedBoot boot loader, which can execute code from the 32 Mbyte on-board flash RAM, as well as load images over the network using TFTP and write to flash.

RedBoot cannot access the external CF or SD cards.  Therefore the portions of Linux that are needed for the initial stages of boot, such as the /boot, /lib and /bin directories, are written to the on-board flash. Once Linux has booted, it can access the external SD or CF cards, which hold the /var, /usr, /opt and /home directories.

The basic steps in booting a Titan or Viper:

1. The RedBoot boot loader program is loaded from the on-board flash
1. RedBoot reads the boot configuration from flash
1. If RedBoot is not interrupted with a ctrl-c within a second, it mounts the Linux root file system from the flash, and loads the Linux kernel, using the name found in the configuration
1. The Linux kernel is run, mounting the file system from the flash
1. Linux eventually mounts the SD or CF card, containing the remaining pieces of Linux
1. After a successful boot, a login prompt is provided on the console port.

## Images

Installing Linux on these systems entails writing 32 MB images to the on-board flash, and larger images to the SD or CF card.

Installation images are contained in this Git repository, in the [images](https://github.com/ncareol/embedded-linux/tree/master/armel/images) directory. 

The images which are written to the on-board flash have "root" in their names, followed by their creation date:
* viper_deb8_root_*.img.xz
* titan_deb8_root_*.img.xz

The images that are written to the external SD or CF cards have "ext" in their names.  In the images directory are compressed tar-balls:

* viper_deb8_ext_*.tar.xz
* titan_deb8_ext_*.tar.xz

As an alternative to the tar-balls, images for SD and CF cards are available for [FTP download](ftp://ftp.eol.ucar.edu/pub/archive/software/armel/images).

## Setting up a TFTP Server
Setting up a TFTP server entails uncompressing and moving the flash "root" images to the tftp directory, typically /var/lib/tftpboot, configuring the xinetd services daemon to provide tftp, and opening the tftp port (67) in your server's firewall.  

An RPM for RedHat systems, **armel-images**, is available, which automates these steps. 

Currently, on a Debian server, you'll have to set things up manually. The images for the on-board flash must be uncompressed on the server, before they are uploaded to the Viper or Titan.

Typically tftp is run from the internet daemon, xinetd.  The file /etc/xinetd.d/tftp is the configuration.  Check that the value of `disable` is `no`, and the `only_from` value, if it exists, allows connections from the local network. On RedHat, run `firewall-config` and set the `tftp` service to be trusted.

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

### Network Configuration

Place the TFTP server on the same subnet as the Titan or Viper. Typically this is a private subnet, with address in the 192.168.0.0/16 or 10.0.0.0/8 ranges. 
These installation instructions assume the TFTP server is at IP address 192.168.0.10. The Titan or Viper is given a temporary address of 192.168.0.64.  Adjust these addresses for your subnet.

## Preparations for Writing external SD or CF Cards

The SD slot on a Titan supports a Standard-Capacity (SDSC) card. High capacity (SDHC) or extended capacity (SDXC) cards are not supported.  The Viper uses a CF (compact flash). 

The SD or CF cards must be at least 512 Mbyte in size, which doesn't leave much space for additional packages, so a minimum of 1 Gbyte is recommended.

To write to the SD or CF, you need a system with a compatible slot or USB adapter, and which can format and write Linux file systems to the flash disks, and write to the disks with the tar command. 

The embedded-armel git repository contains scripts to do the above, and tar images to be written to the cards.  First clone the repository on the server system where you'll be writing the SD or CF cards:

    git clone https://github.com/ncareol/embedded-linux

## Console Connection

Connect a serial cable to the console port of the Titan or Viper, and run a terminal emulation program, such as minicom on the server system, at 115200 baud, N81.

Power up the Viper/Titan, then interrupt the boot with a ctrl-c within a second after seeing the "+" sign in the terminal window. You should see the RedBoot prompt:

    RedBoot>

## Installing Linux on a Titan

See [Installing Images on a Titan](https://github.com/ncareol/embedded-linux/wiki/Installing-Debian-8-on-a-Eurotech-Titan)

## Installing Linux on a Viper

See [Installing Images on Viper](https://github.com/ncareol/embedded-linux/wiki/Installing-Debian-8-on-a-Eurotech-Viper)

### Final Installation Steps

Reboot the system after installing the images. Login to the root account from the console. The initial root password is ncareol. Change the root password.

    passwd

Choose a timezone if you don't want UTC

    cp /usr/share/zoneinfo/US/Mountain /etc/localtime

The Viper or Titan is initially configured as a DHCP client. If a router on your subnet provides DHCP, routing and DNS then you can update Debian and install additional software packages from Debian servers on the internet.

Update packages. These steps will take an hour or more to finish.

    apt-get update
    apt-get upgrade

## EOL Debian Repository
ftp://ftp.eol.ucar.edu/pub/archive/software/debian contains packages for armel systems, including the latest versions of the linux-image, and pxaregs packages for Titan and Viper.  

### eol-repo package

Installation of the `eol-rep` package will add the EOL Debian repository to the list of repositories that are searched when installing packages.  To install it:

    cd /tmp    
    curl ftp://ftp.eol.ucar.edu/pub/archive/software/debian/eol-repo.deb -o eol-repo.deb
    sudo dpkg -i eol-repo.deb

It creates a file, **/etc/apt/sources.list.d/eol.list**, with the following contents:

    deb ftp://ftp.eol.ucar.edu/pub/archive/software/debian/ jessie main
    deb-src ftp://ftp.eol.ucar.edu/pub/archive/software/debian/ jessie main


## Cross Development for ARMv5 Systems
Emdebian (emdebian.org) provides tool chains for cross-compiling C and C++ programs on a Debian build system.

There are images at docker.com for doing cross-compiling for armel. See https://hub.docker.com/repository/docker/ncar/nidas-build-debian-armel.

A script, **run_podman.sh**, for starting the armel container with podman is in the NIDAS tree at https://github.com/ncareol/nidas, in the **scripts** directory.

## Kernel Source
The modified kernel source is at github: https://github.com/ncareol/linux-stable-armel. That repository is a submodule of https://github.com/ncareol/embedded-linux.  To retrieve that submodule with embedded-linux, do a recursive clone:
 
    git clone --recursive https://github.com/ncareol/embedded-linux

The `armel/kernel` directory contains the Titan and Viper kernel configs, build scripts, and the linux-stable-armel submodule.  The Titan and Viper kernels in the images are built from branch **branch-v3.16-eol1**.

## PC104 Idiosyncracies

### 100 Ohm Pulldown Often Required

My understanding of PC104 interrupts is that the CPU host should let the IRQ line float (aka high-impedence tri-state). The peripheral card drives it high on an interrupt, and then either drives it low after the interrupt is serviced, or lets it float, in which case a passive pull-down resistor (typically 1K Ohm) is present on the IRQ line to pull it to the low state.

However on Vipers and Titans, the CPU seems to be pulling the PC104 IRQ lines high, and unless the peripheral card actively pulls it low, a 100 Ohm pull down resistor must be present on that IRQ.  A 1K Ohm resistor is not sufficient to pull it down.

### PC104 IRQ Mapping on Titans

Eurotech errata "[TITAN PC/104 IRQ documentation error AEL v4i5](ftp://ftp.eurotech-ltd.co.uk/TITAN/AEL_4i5/)" describes a change on V2 Titans in the bit mapping in the I1_REG and I2_REG PC104 IRQ status registers to PC104 IRQ numbers. Calling it a "documentation error", rather than a bug, is amusing, since it is a change from the mapping that had been consistent across Viper V1 and V2 and Titan V1, with no change in functionality. 

Starting with the kernel package **linux-image-3.16.0-titan2_1.0-70.24_armel.deb** in **titan_deb8_root_20160518.img** on this repository, this issue is corrected in the kernel and no special user workarounds are necessary.

### PC104 Interrupt Watchdog

On rare occasions we have seen PC104 interrupts cease from a serial card on a Titan. The system is up, the IRQ line is high, but the interrupt service routine is no longer being called. Shorting the IRQ line to ground for an instant (which is not generally advised) seems to get the CPLD's attention and results in interrupts resuming without rebooting.

To work around this problem, a kernel timer function now runs on Titans every 0.1 second as a watchdog. If any PC104 interrupts are enabled, but no ISR has been called in the last second, then the ISRs for all enabled interrupts are called. This should not cause problems for drivers and cards that can operate in a shared interrupt mode, where the driver can detect if the card actually needs service.

## System Recovery

If the system won't boot completely, perhaps due to a corrupted configuration file, such as /etc/fstab, an external flash that won't mount, or to reset the root password, you can boot into the /bin/ash shell or to the single-user run-level, and may be able to correct the situation.

Interrupt RedBoot with a ctrl-C, and display the boot script and boot parameters with the **fconfig -l** command. This example is from a Titan.  The Viper uses different **clock** parameters and the root file system is on **/dev/mtdblock2**.
    
    fconfig -l
    Run script at boot: true
    Boot script: 
    .. {ROM}clock -L 16 -N 4
    .. {ROM}mount -t jffs2 -f filesystem
    .. {ROM}load -r -b %{FREEMEMLO} %{kernel}
    .. {ROM}exec -c %{cmdline}
    ...
    alias/kernel: /boot/vmlinuz-3.16.0-titan2
    alias/cmdline: "root=/dev/mtdblock1 rootfstype=jffs2 ro console=ttyS0,115200 earlyprintk=serial"
    alias/suboot: "root=/dev/mtdblock1 rootfstype=jffs2 ro console=ttyS0,115200 earlyprintk=serial init=/bin/ash"

### Single User Boot

To boot to run-level 1, single user, enter the "clock", "mount" and "load" RedBoot commands as above, and then specify the full "exec" command, adding the word "single" to the boot parameters that are specified in the **cmdline** alias, which is executed in the last step in the boot script. 

On Titan:

    clock -L 16 -N 4
On Viper:

    clock -l 27 -m 4 -n 10        
Then:

    mount -t jffs2 -f filesystem
    load -r -b %{FREEMEMLO} %{kernel}
On Titan:

    exec -c "root=/dev/mtdblock1 rootfstype=jffs2 ro console=ttyS0,115200 earlyprintk=serial single"
On Viper:

    exec -c "root=/dev/mtdblock2 rootfstype=jffs2 ro console=ttyS0,115200 earlyprintk=serial single"
### Boot to /bin/ash
To fix more severe problems, you can boot to the /bin/ash shell. To do that, you execute the **suboot** alias, which has the additional **init=/bin/ash** parameter, the system will boot into that shell, which you can use to repair the system. Cut and paste the commands from the boot script, substituting **suboot** for **cmdline**:

On Titan:

    clock -L 16 -N 4
On Viper:

    clock -l 27 -m 4 -n 10        
Then:

    mount -t jffs2 -f filesystem
    load -r -b %{FREEMEMLO} %{kernel}
    exec -c %{suboot}

Once the shell has started you can mount the /proc file system and mount root read-write:

    mount -t proc proc /proc
    mount -o rw,remount /

In this state, some commands, such as **vi**, are only available as busybox sub-commands.  To edit a file, for example:

    busybox vi /etc/fstab
To fsck the external drive on a Titan:

    fsck /dev/mmcblk0p1

To reboot, do a sync and power cycle the system:

    sync

## Backup Kernel

Two Linux kernels are installed on the system.  On Titans:

    ls /boot
    ...
    vmlinuz-3.16.0-titan1
    vmlinuz-3.16.0-titan2

on Vipers:

    vmlinuz-3.16.0-viper1
    vmlinuz-3.16.0-viper2

The *titan1 and *viper1 kernels are the fall-back kernels in case the "2" kernels become unboot-able for some reason.  The intent is that the "1" kernels are static and are typically not updated.

### Check Available Kernels from RedBoot

From the RedBoot prompt, you can list files on the flash drive:

    mount -t jffs2 -f filesystem
    ls -d /boot

### Boot Backup Kernel

  To boot the fall-back kernel, use its name in the third line of the boot sequence:
   
    clock -L 16 -N 4
    mount -t jffs2 -f filesystem
    load -r -b %{FREEMEMLO} /boot/vmlinuz-3.16.0-titan1

Then either boot into single user mode:

    exec -c %{suboot} 
or for a complete boot:

    exec -c %{cmdline} 