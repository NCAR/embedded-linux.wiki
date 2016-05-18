# [Eurotech Titan](http://www.eurotech.com/en/products/TITAN)

## Bootup Sequence

The basic steps in booting a Titan:

1. The RedBoot boot loader program is read and executed from the on-board flash
1. RedBoot reads configuration parameters from flash
1. If RedBoot is not interrupted with a ctrl-c within a second, it reads the Linux root file system from the flash, and loads the Linux kernel, using the name found in the configuration
1. The Linux kernel is run, mounting the file system from the flash
1. Linux eventually mounts the SD card, which contains the remaining stuff needed by Linux
1. After a successful boot, a login prompt is provided on the console port.

Therefore, preparing a Titan means writing the necessary configuration and images to the on-board flash and external SD card.

See [Titan Flash Layout](https://github.com/ncareol/embedded-armel/wiki/Saving-Images). The on-board Titan flash is small, only 32 MBytes, and is not upgrade-able. Therefore the installation of Debian Linux is split between the flash and the external SD. The directories /lib, /etc, /bin, /sbin and /boot are placed on the flash, and /usr, /var, /opt and /home are placed on the SD.

## Installing Images to Titan Flash

First configure a TFTP server. It should be connected to the same subnet as the Titan. The images for the Titan (titan_fis_rb_20160308.img and titan_deb8_root_20160518.img) are installed in the tftpboot directory (/var/lib/tftpboot on RedHat systems) of the server.

The following assumes the server is at IP address 192.168.0.10.

With a terminal emulation program (minicom, hyperterm) connected to the Titan console (115200,N,8,1), boot the Titan and interrupt the boot within a second with ctrl-c to get the RedBoot prompt.

## Writing FIS Directory and RedBoot Config

If RedBoot displays the following, it means the FIS directory and RedBoot configuration (3rd and 4th partitions) have not been initialized:

    +**Warning** FLASH configuration checksum error or invalid key
    Use 'fconfig -i' to [re]initialize database

To write those partitions, do

    ip_address -l 192.168.0.64 -h 192.168.0.10
    load -r -b %{FREEMEMLO} titan_fis_rb_20160308.img
    fis write -f 0x01fe0000 -l 0x20000 -b %{FREEMEMLO}

The load step should be very quick. If it takes longer than a second or two, there is something wrong with the network connection, a firewall is blocking the transfer, or TFTP is not configured correctly on your server. Those issues must be resolved before proceeding.

Answer 'y' when prompted to over-write the flash.  Reset RedBoot, and interrupt the boot again with ctrl-C to get the "RedBoot>" prompt.

Use the "fis list" and "fconfig -l" commands to display the new FIS directory and the RedBoot configuration:

    fis list                                                               
    Name              FLASH addr  Mem addr    Length      Entry point               
    RedBoot           0x00000000  0x00000000  0x00040000  0x00000000                
    filesystem        0x00040000  0x00000000  0x01FA0000  0x00000000                
    FIS directory     0x01FE0000  0x00000000  0x0001F000  0x00000000                
    RedBoot config    0x01FFF000  0x00000000  0x00001000  0x00000000 

    fconfig -l                                                                                       
    Run script at boot: true                                                                                  
    Boot script:                                                                                              
    .. {ROM}clock -L 16 -N 4                                                                                  
    .. {ROM}mount -t jffs2 -f filesystem                                                                      
    .. {ROM}load -r -b %{FREEMEMLO} %{kernel}                                                                 
    .. {ROM}exec -c %{cmdline}                                                                                
                                                                                                          
    Boot script timeout (1000ms resolution): 1                                                                
    Use BOOTP for network configuration: false                                                                
    Gateway IP address: 0.0.0.0                                                                               
    Local IP address: 0.0.0.0                                                                                 
    Local IP address mask: 0.0.0.0                                                                            
    Default server IP address: 0.0.0.0                                                                        
    Console baud rate: 115200                                                                                 
    DNS server IP address: 0.0.0.0                                                                            
    GDB connection port: 9000                                                                                 
    Force console for special debug messages: false                                                           
    Network debug at boot time: false                                                                         
    alias/kernel: /boot/vmlinuz-3.16.0-titan2                                                                 
    alias/cmdline: "root=/dev/mtdblock1 rootfstype=jffs2 ro console=ttyS0,115200 earlyprintk=serial"          
    alias/suboot: "root=/dev/mtdblock1 rootfstype=jffs2 ro console=ttyS0,115200 earlyprintk=serial init=/bin/ash"                                                      
   
## Writing Linux File System to On-board Flash

Then write the Linux file system to the second partition on the flash:

    ip_address -l 192.168.0.64 -h 192.168.0.10
    load -r -b %{FREEMEMLO} titan_deb8_root_20160518.img          
    fis write -f 0x40000 -l 0x01FA0000 -b %{FREEMEMLO}

This load takes about a minute, the write step several minutes.

Next, the remaining portions of Linux must be written to an SD card.

## Writing Remaining Portions of Linux to SD Card

The capacity of the SD card should be at least 512 Mbytes, which however doesn't provide much space for log files and additional packages, so using a 1Gbyte or larger card is recommended.

On the system where you previously cloned the embedded-armel git repository, insert the SD card. Your system will probably auto-mount it for you. First you need to know the device name of the SD.

### SD Device Name

On Linux, enter the "mount" command to see mounted file systems and their device names. If you are accessing the SD card via a USB adapter, the device name will likely be of the form /dev/sdXN, where X is a letter 'a', 'b', 'c', etc, and N indicates the partition number on the SD, starting at 1.

    mount | grep /dev/sd

If your system has a SD slot, as on many laptops, the device name will likely be of the form /dev/mmcblk0pN, where N is a digit, and pN is the partition number:

    mount | grep /dev/mmcblk

Many Linux distributions mount removable disks at a subdirectory of  **/var/run/media**, so this command can also be used to look for the disk device name:

    mount | grep media

Note that the system hard disk may also have a name beginning with /dev/sd.  You don't want to reformat your system disk!  Make sure your device name corresponds to the SD card,

The system logs should also give information on the SD device name. Run journalctl immediately after inserting the SD card:

    journalctl -e 

### Formatting SD card

This procedure will, of course, remove all existing data on the SD card.

To format the SD, you need the device name of the entire disk without the partition number.  If the SD is mounted as **/dev/sde1**, then the device name of the entire disk is **/dev/sde**.  If the SD is mounted as **/dev/mmcblk0p1** the device name of the entire disk is **/dev/mmcblk0**.

It simplifies things to save the name of the device in a shell variable. For example:

    sddev=/dev/mmcblk0
or
    sddev=/dev/sde

Change to the **scripts** directory in the embedded-armel directory you cloned from git.  Do:

    ./format_ext_disk.sh  $sddev 1000

The second argument is the desired size of the first partition, in MBytes.  Any remaining space on the SD will be formatted as a second partition, which can be mounted as **/home**.  

The script will try to un-mount all the partitions before formatting the SD.

The above example provides a workable layout on a 2 Gbyte SD card, allocating 1 Gbyte for system directories and the rest for /home. You can use a USB flash drive if you need more space for data.

### Writing Tar Image to SD

After formatting, remove and re-insert the SD card.  Your system should re-mount it.  Determine the directory name of the first partition:

    mount | grep $sddev

On RedHat linux systems it should be of the form **/run/media/user/root**.

Change to the **images** directory, write the tar-ball to the directory:

    ../scripts/restore_ext_media.sh titan_deb8_ext_20160518.tar.xz /run/media/user/root