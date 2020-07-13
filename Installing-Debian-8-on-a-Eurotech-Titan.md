# [Eurotech Titan](http://www.eurotech.com/en/products/TITAN)

Also see [ARMv5 Systems at NCAR EOL](https://github.com/ncareol/embedded-linux/wiki/ARMv5-Systems-at-NCAR-EOL)

## Writing FIS Directory and RedBoot Config

If RedBoot displays the following, it means the FIS directory and RedBoot configuration (3rd and 4th partitions) have not been initialized:

    +**Warning** FLASH configuration checksum error or invalid key
    Use 'fconfig -i' to [re]initialize database

To write those partitions, use these RedBoot commands:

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
    load -r -b %{FREEMEMLO} titan_deb8_root_20160927.img          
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

The entire SD will be overwritten. To do this, you need the device name of the entire disk without the partition number.  If the SD is mounted as **/dev/sde1**, then the device name of the entire disk is **/dev/sde**.  If the SD is mounted as **/dev/mmcblk0p1** the device name of the entire disk is **/dev/mmcblk0**.

It simplifies things to save the name of the device in a shell variable. For example:

    sddev=/dev/mmcblk0
or

    sddev=/dev/sde

### Writing 2 GB Images to SD

At [ftp://ftp.eol.ucar.edu/pub/archive/software/armel/images/](ftp://ftp.eol.ucar.edu/pub/archive/software/armel/images/) are prepared images that can be easily written to 2 GB SD cards

* [titan_deb8_ext_20160927_2GB.bmap] (ftp://ftp.eol.ucar.edu/pub/archive/software/armel/images/titan_deb8_ext_20160814_2GB.bmap)
* [titan_deb8_ext_20160927_2GB.img.xz](ftp://ftp.eol.ucar.edu/pub/archive/software/armel/images/titan_deb8_ext_20160814_2GB.img.xz)

The images can be written to the SD card with the unix dd command, or with bmaptool, a python app available at https://github.com/tizenorg/tools.bmap-tools.  bmaptool is faster than dd, but dd works fine if bmaptool is not available.

#### Writing images with bmaptool

Install bmaptool if needed:

    cd my_git_place
    git clone https://github.com/tizenorg/tools.bmap-tools.git 
    PATH=$PWD/bmap-tools:$PATH

Download the bmap and image and write them:

    image=titan_deb8_ext_20160927_2GB
    sudo bmaptool copy --bmap $image.bmap $image.img.xz $sddev

#### Writing images with dd

Download the img.xz file and decompress it:

    image=titan_deb8_ext_20160927_2GB
    xv --decompress $image.img.xz

Write to SD

    sudo dd if=$image.img bs=4096 of=$sddev

Once this is finished, you can insert the SD in the Titan, and boot it.

### Manual Format and un-tar

If the above image does not fit on your SD card, you can manually format the card and use tar to write the contents.

#### Formatting SD card

This procedure will, of course, remove all existing data on the SD card.

If you haven't already, clone the **embedded-linux** git repository:

    cd my_git_place
    git clone https://github.com/ncareol/embedded-linux

Change to the **scripts** directory and format the SD:

    cd embedded-linux/scripts
    ./format_ext_disk.sh  $sddev 1000

The second argument is the desired size of the first partition, in MBytes.  Any remaining space on the SD will be formatted as a second partition, which can be mounted as **/home**.  

The script will try to un-mount all the partitions before formatting the SD.

The above example provides a workable layout on a 2 Gbyte SD card, allocating 1 Gbyte for system directories and the rest for /home. You can use a USB flash drive if you need more space for data.

#### Writing Tar Image to SD

After formatting, remove and re-insert the SD card.  Your system should re-mount it.  Determine the mount point of the first partition:

    mount | grep $sddev

On RedHat linux systems it should be of the form **/run/media/user/root**.

Change to the **armel/images** directory of **embedded-linux**, and write the tar-ball to the directory:

    cd ../armel/images
    ../../scripts/restore_ext_media.sh titan_deb8_ext_20160927.tar.xz /run/media/user/root

## Next installation steps
After writing the on-board flash and the SD card, you can reboot the titan. The initial password for the root account is `ncareol`.  It should be changed, of course.  For further steps, see [installation steps](https://github.com/ncareol/embedded-linux/wiki/ARMv5-Systems-at-NCAR-EOL#final-installation-steps).
