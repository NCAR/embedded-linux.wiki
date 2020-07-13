# [Eurotech Viper](http://www.eurotech.com/en/products/VIPER)

See [ARMv5 Systems at NCAR EOL](https://github.com/ncareol/embedded-linux/wiki/ARMv5-Systems-at-NCAR-EOL)

The Viper is no longer manufactured, and has been replaced with the Titan.  The two systems are similar and the procedure for installing Linux on a Viper is very similar to that for the Titan. See [Installing Debian 8 on a Eurotech Titan](https://github.com/ncareol/embedded-linux/wiki/Installing-Debian-8-on-a-Eurotech-Titan).

**Warning**: the addresses for writing images to the flash are different between the Viper and Titan. Make sure you're entering the right addresses, otherwise you could _brick it_!

## Writing Linux File System to On-board Flash

First update the FIS and RedBoot configuration on the flash with these RedBoot commands:

    ip_address -l 192.168.0.64 -h 192.168.0.10
    load -r -b %{FREEMEMLO} viper_fis_rb_20160909.img
    fis unlock -f 0x0 -l 0x20000
    fis write -f 0x0 -l 0x20000 -b %{FREEMEMLO}

The load step should be very quick. If it takes longer than a second or two, there is something wrong with the network connection, a firewall is blocking the transfer, or TFTP is not configured correctly on your server. Those issues must be resolved before proceeding.

Answer 'y' when prompted to over-write the flash.

After writing the FIS directory and the RedBoot config, use the "fis list" and "fconfig -l" commands to display the FIS directory and the RedBoot configuration.

Then write the Linux file system to the third partition on the flash:

    load -r -b %{FREEMEMLO} viper_deb8_root_20160909.img
    fis unlock -f 0x20000 -l 0x01FE0000
    fis write -f 0x20000 -l 0x01FE0000 -b %{FREEMEMLO}

This load takes about a minute, the write step several minutes.

Next, the remaining portions of Linux must be written to the CF.

## Writing Remaining Portions of Linux to CF Card

I recommend using at least a 1 Gbyte CF.

On the system where you previously cloned the embedded-linux git repository, insert the CF card. Your system will probably auto-mount it for you. First you need to know the device name of the CF.

### Device Name

On Linux, enter the "mount" command to see mounted file systems and their device names. The device name will likely be of the form /dev/sdXN, where X is a letter 'a', 'b', 'c', etc, and N indicates the partition number on the SD, starting at 1.

    mount | grep /dev/sd

Note that the system disk may also have a name beginning with /dev/sd.  You don't want to reformat your system disk!  Make sure your device name corresponds to the CF.

The system logs should also give information on the CF device name. Run journalctl immediately after inserting the SD card:

    journalctl -e 

The entire CF will be overwritten. To do this, you need the device name of the entire disk without the partition number.  If the CF is mounted as **/dev/sde1**, then the device name of the entire disk is **/dev/sde**. 

It simplifies things to save the name of the device in a shell variable. For example:

    cfdev=/dev/sde

### Writing 1 GB Images to CF with bmaptool

At [ftp://ftp.eol.ucar.edu/pub/archive/software/armel/images/](ftp://ftp.eol.ucar.edu/pub/archive/software/armel/images/) are prepared images that can be written to 1 GB CF cards.  

* [viper_deb8_ext_20160814_1GB.bmap](ftp://ftp.eol.ucar.edu/pub/archive/software/armel/images/viper_deb8_ext_20160909_1GB.bmap)
* [viper_deb8_ext_20160814_1GB.img.xz](ftp://ftp.eol.ucar.edu/pub/archive/software/armel/images/viper_deb8_ext_20160909_1GB.img.xz)

The images can be written to the CF card with the unix dd command, or with [bmaptool](https://github.com/tizenorg/tools.bmap-tools).  bmaptool speeds up the writing, but if you're just writing one or two cards, it may be easiest to just use dd.

## Writing images with bmaptool
Install bmaptool if needed:

    cd my_git_place
    git clone https://github.com/tizenorg/tools.bmap-tools.git 
    PATH=$PWD/bmap-tools:$PATH

Download the bmap and image and write them:

    image=viper_deb8_ext_20160909_1GB
    sudo bmaptool copy --bmap $image.bmap $image.img.xz $cfdev

#### Writing images with dd

Download the img.xz file and decompress it:

    image=viper_deb8_ext_20160909_1GB
    xv --decompress $image.img.xz

Write to SD

    sudo dd if=$image.img bs=4096 of=$cfdev

Once this is finished, you can insert the CF in the Viper, and boot it.

### Manual Format and un-tar

If the above image does not fit on your CF card, you can manually format the card and use tar to write the contents.

#### Formatting the CF

If you haven't already, clone the **embedded-linux** git repository:

    git clone https://github.com/ncareol/embedded-linux

Change to the **scripts** directory and format the CF:

    cd embedded-linux/scripts
    ./format_ext_disk.sh  $cfdev 850

The second argument is the desired size of the first partition, in MBytes.  Any remaining space on the CF will be formatted as a second partition, which can be mounted as **/home**.

The script will try to un-mount all the partitions before formatting the CF.

The above example provides a workable layout on a 1 Gbyte CF, allocating 850 Mbyte for system directories and the rest for a small /home. You can use a USB flash drive if you need more space for data.

### Writing Tar Image to CF

After formatting, remove and re-insert the CF card.  Your system should re-mount it.  Determine the directory name of the first partition:

    mount | fgrep $cfdev

On RedHat linux systems it should be of the form **/run/media/user/root**.

Change to the **armel/images** directory of **embedded-linux** and write the tar-ball to the directory:

    cd ../armel/images
    ../../scripts/restore_ext_media.sh viper_deb8_ext_20160909.tar.xz <directory>

## Next installation steps
After writing the on-board flash and the CF card, you can reboot the viper. The initial password for the root account is `ncareol`.  It should be changed, of course.  For further steps, see [installation steps](https://github.com/ncareol/embedded-linux/wiki/ARMv5-Systems-at-NCAR-EOL#final-installation-steps).