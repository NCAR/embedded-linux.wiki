These are notes about installing Raspbian on a Pi 2 to be used for NIDAS data acquisition. 

Raspian is a Debian distribution for ARMv6 CPUs.  The Pi 1 is an ARMv6 CPU, whereas the 2 is an ARMv7, but is backwards compatible with an ARMv6, and so Raspbian works on both systems.

This is basically the same procedure as you'll find on [Raspbian download](https://www.raspberrypi.org/downloads/raspbian/) and [Raspian linux install](https://www.raspberrypi.org/documentation/installation/installing-images/linux.md), just tailored a bit.

## Download Raspian Jessie
Download raspian-jessie-lite.zip from https://www.raspberrypi.org/.  Since we don't use the graphical interface, jessie-lite will be sufficient for our needs, but you can install the whole distro if you want.

As of June, 23 2016 the latest image was 2016-05-27-raspbian-jessie-lite.zip.

## Installing bmap-tools

bmap-tools provide a quick way to download images. They are available from git:

    cd my_git_place
    git clone git://git.infradead.org/users/dedekind/bmap-tools.git
    PATH=$PWD/bmap-tools:$PATH

## Installing Image to SD card on Linux system.

This procedure should work any Linux system which can access a micro-SD card, either using a micro-SD adapter in an SD slot or through a USB adapter. It could be done on a Raspberry Pi with a USB adaptor.

Insert SD card, wait a second or two then determine the device name of the micro-SD:

    mount | grep media

Usually the SC card appears as /dev/mmcblk0, though if you access it via a USB adaptor, it may be /dev/sdX, where X is 'a', or 'b', etc.  Set a bash shell variable to the name of the device. for example:

    fdev=/dev/mmcblk0

Unmount all partitions:

    umount $fdev*

Check that they all unmounted:

    mount | grep media

Writing the image to the SD disk with bmaptool is faster than using dd. But bmaptool can't uncompress .zip files, so it must be uncompressed first. Save the name of the image, then uncompress:

    image=2016-05-27-raspbian-jessie-lite
   
    unzip $image.zip

Copy the image with bmaptool under sudo:
    
    sudo $(which bmaptool) copy --nobmap $image.img $fdev

Writing this image to a 32 GB SD resulted in this on bootup of a RPi2:

    Filesystem      Size  Used Avail Use% Mounted on
    /dev/root        29G  849M   27G   4% /
    /dev/mmcblk0p1   63M   21M   43M  33% /boot

Expand partition 2 to 4 GB, add a 3rd partition for /home:

    sudo fdisk $fdev
    d
    2
    n
    p
    2
    137216    (the Start sector of partition 2, /dev/mmcblk0p2)
    +4G
    p
    n
    p
    3
    8525824   (one greater than the End sector of partition 2)
    return    (rest of disk)
    w

Resize the file system on the second partition:
    sudo resize2fs ${fdev}p2

Create a file system on the third, home partition:

    sudo mkfs.ext4 ${fdev}p3

Remove the SD card when done.  Insert in the Pi and boot.

## Pi Customization

Insert SD in the Pi, boot, login as pi user, password raspberry.

    df -h
    Filesystem      Size  Used Avail Use% Mounted on
    /dev/root       1.2G  815M  290M  74% /
    devtmpfs        459M     0  459M   0% /dev
    tmpfs           463M     0  463M   0% /dev/shm
    tmpfs           463M  6.2M  457M   2% /run
    tmpfs           5.0M  4.0K  5.0M   1% /run/lock
    tmpfs           463M     0  463M   0% /sys/fs/cgroup
    /dev/mmcblk0p1   60M   20M   41M  34% /boot

    uname -a
    Linux raspberrypi 4.1.18-v7+ #846 SMP Thu Feb 25 14:22:53 GMT 2016 armv7l GNU/Linux

Set the EDITOR environment variable:

    export EDITOR=vi

Setup system clock:

    sudo systemctl stop systemd-timesyncd
    sudo systemctl disable  systemd-timesyncd

    sudo apt-get install chrony

    sudoedit /etc/chrony/chrony.conf

Add lines for your network, eg:

    server tardis.ntp.ucar.edu offline minpoll 8
    initstepslew 30 tardis.ntp.ucar.edu

    sudo systemctl enable chrony
    sudo systemctl start chrony

Old way with systemd-timesyncd:

    systemctl enable systemd-timesyncd

    sudoedit /etc/systemd/timesyncd.conf
    Servers= tardis.ntp.ucar.edu 128.117.80.253 128.117.80.254

    systemctl start systemd-timesyncd
    systemctl disable hwclock-save

Add and entry for /home to /etc/fstab: 

    sudoedit /etc/fstab

    /dev/mmcblk0p3  /home           ext4    defaults,noatime  0       3

Move existing /home to the new partition on SD card. First install rsync:

    apt-get update
    apt-get upgrade
    apt-get install rsync

    sudo su -
    cd /
    mv home home.old
    mkdir home
    mount /home 
    rsync -a /home.old/ /home

logout, log back in as pi with the new /home. Remove the old:

    sudo rm -rf /home.old

## Stress Test

Building a kernel is a good stress test. From the [instructions at raspberrypi.org](https://www.raspberrypi.org/documentation/linux/kernel/building.md):

    sudo apt-get install build-essential git bc

    mkdir git
    cd git
    git clone --depth=1 https://github.com/raspberrypi/linux
    cd linux

As of Mar 16, 2016, the  version of the source was 4.1.1, the current branch was "*rpi-4.1.y".  

    make kernelversion
    git branch
    
    make bcm2709_defconfig
    cp .config ../rpi2-config
    time make -j4 zImage modules dtbs >& ../build.log &

On a Pi 2, time reported:

    real    102m17.338s
    user    372m29.280s
    sys     20m47.590s

This is 1 hours 42 minutes of real time and 372+20=392 minutes of CPU time spread over 4 cores, for an average of 1 hour 38 minutes each.
