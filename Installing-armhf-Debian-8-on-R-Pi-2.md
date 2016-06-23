This is some info on how to install and run a Debian 8 ARMv7, armhf distribution, as opposed to Raspbian, on a Raspberry Pi 2.  

## Warning

In my initial attempt, I could not get this to work well.  
 1. Under load, such as building a kernel, it would eventually freeze up with "rcu_preempt self-detected stall on CPU { 0}" errors.
 1. /proc/cpuinfo only listed 1 processor.
 1. Chrony would fail, reporting "adjtimex" error, which might be fixed with a new kernel. (I didn't investigate using systemd-timesyncd).

Therefore, as of now I'm going back to Raspbian, and these notes are for possible future reference...

## Download

See the instructions at [http://sjoerd.luon.net/posts/2015/02/debian-jessie-on-rpi2/](http://sjoerd.luon.net/posts/2015/02/debian-jessie-on-rpi2/).

From that site, download jessie-rpi2-20150705.img.gz

### Installing Debian on micro-SD from under Linux

1. Insert micro-SD. On my RedHat system the disk device file was /dev/mmcblk0, but you should check your system logs or mounted file systems to make sure. Existing partitions on the disk will also be automatically mounted. All partitions must be unmounted before overwriting the disk:

        mount | fgrep mmcblk0 | awk '{print $1}'
        umount /dev/mmcblk0p1
        unmount ...

1. Install bmaptool, and use it to copy the image to the SD disk:

        git clone git://git.infradead.org/users/dedekind/bmap-tools.git
        cd bmap-tools
        ./bmaptool copy --nobmap ~/Downloads/jessie-rpi2-20150705.img.gz /dev/mmcblk0

Plug SD into Pi 2. Boot with either a HDMI/USB monitor/keyboard or a serial console.  Login as "root", password "debian".

Change password, re-create ssh keys:

    passwd
    rm /etc/ssh/ssh_host_*_key*
    dpkg-reconfigure openssh-server

Add additional packages:

    apt-get update
    apt-get install chrony

Unfortunately chrony does not run, dying with a "adjtimex" error.  So the above image needs some fixes.  I am building a new kernel in package form to fix it.  


