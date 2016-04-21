# [Eurotech Viper](http://www.eurotech.com/en/products/VIPER)

The Viper is no longer manufactured, and has been replaced with the Titan.  The two systems are very similar and the procedure for installing Linux on a Viper is very similar to that for the Titan. See [Installing Images on a Titan](https://github.com/ncareol/embedded-armel/wiki/Installing-Images-on-a-Titan).

**Warning**: the addresses for writing images to the flash are different between the Viper and Titan. Make sure you're entering the right addresses, otherwise you could _brick it_!
## Bootup Sequence

The basic steps in booting a Viper:

1. The RedBoot boot loader program is read and executed from the on-board flash
1. RedBoot reads configuration parameters from flash
1. If RedBoot is not interrupted with a ctrl-c within a second, it reads the Linux root file system from the flash, and loads the Linux kernel, using the name found in the configuration
1. The Linux kernel is run, mounting the file system from the flash
1. Linux eventually mounts the compact-flash card (CF), which contains the remaining stuff needed by Linux
1. After a successful boot, a login prompt is provided on the console port.

Therefore, preparing a Viper means writing the necessary configuration and images to the on-board flash and external CF card.

See [Viper Flash Layout](https://github.com/ncareol/embedded-armel/wiki/Saving-Images#viper-flash-layout).  The on-board Viper flash is small, only 32 MBytes, and is not upgrade-able. Therefore the installation of Debian Linux is split between the flash and the external CF. The system directories /lib, /etc, /bin, /sbin and /boot are placed on the flash, and /usr, /var, /opt and /home are placed on the CF.

## Installing Images to Viper Flash

As for a Titan, first configure a TFTP server. It should be connected to the same subnet as the Viper. The images for the Viper (viper_fis_rb_20160414.img and viper_deb8_root_20160414.img) are installed in the tftpboot directory (/var/lib/tftpboot on RedHat systems) of the server.

The following assumes the server is at IP address 192.168.0.10.
With a terminal emulation program (minicom, hyperterm) connected to the Viper console (115200,N,8,1), boot the Viper and interrupt the boot with ctrl-c to get the RedBoot prompt.
                                     
## Writing Linux File System to On-board Flash

First update the FIS and RedBoot configuration on the flash:

    ip_address -l 192.168.0.64 -h 192.168.0.10
    load -r -b %{FREEMEMLO} viper_fis_rb_20160414.img
    fis unlock -f 0x0 -l 0x20000
    fis write -f 0x0 -l 0x20000 -b %{FREEMEMLO}

The load step should be very quick. If it takes longer than a second or two, there is something wrong with the network connection, a firewall is blocking the transfer, or TFTP is not configured correctly on your server. Those issues must be resolved before proceeding.

Answer 'y' when prompted to over-write the flash.

After writing the FIS directory and the RedBoot config, use the "fis list" and "fconfig -l" commands to display the FIS directory and the RedBoot configuration.

Then write the Linux file system to the third partition on the flash:

    load -r -b %{FREEMEMLO} viper_deb8_root_20160420.img
    fis unlock -f 0x20000 -l 0x01FE0000
    fis write -f 0x20000 -l 0x01FE0000 -b %{FREEMEMLO}

This load takes about a minute, the write step several minutes.

Next, the remaining portions of Linux must be written to the CF.

## Writing Remaining Portions of Linux to CF Card

I recommend using at least a 1 Gbyte CF.

On the system where you previously cloned the embedded-armel git repository, insert the CF card. Your system will probably auto-mount it for you. First you need to know the device name of the CF.

### Device Name

On Linux, enter the "mount" command to see mounted file systems and their device names. The device name will likely be of the form /dev/sdXN, where X is a letter 'a', 'b', 'c', etc, and N indicates the partition number on the SD, starting at 1.

    mount | grep /dev/sd

Note that the system disk may also have a name beginning with /dev/sd.  You don't want to reformat your system disk!  Make sure your device name corresponds to the CF.

The system logs should also give information on the CF device name. Run journalctl immediately after inserting the SD card:

    journalctl -e 

### Formatting the CF

To format the CF, you need the device name of the entire disk without the partition number.  If the CF is mounted as **/dev/sde1**, then the device name of the entire disk is **/dev/sde**.

Change to the **scripts** directory in the embedded-armel directory you cloned from git.  Do:

    ./format_ext_disk.sh  <entire-disk-device> 850

where <entire-disk-device> is the device name you determined above, **/dev/sde**.

The second argument is the desired size of the first partition, in MBytes.  Any remaining space on the CF will be formatted as a second partition, which can be mounted as **/home**.

The script will try to un-mount all the partitions before formatting the CF.

The above example provides a workable layout on a 1 Gbyte CF, allocating 850 Mbyte for system directories and the rest for a small /home. You can use a USB flash drive if you need more space for data.

### Writing Tar Image to CF

After formatting, remove and re-insert the CF card.  Your system should re-mount it.  Determine the directory name of the first partition:

    mount | fgrep <entire-disk-device>

On RedHat linux systems it should be of the form **/run/media/user/root**.

Change to the **images** directory, write the tar-ball to the directory:

    ../scripts/restore_ext_media.sh viper_deb8_ext_20160420.tar.xz <directory>