## Raspberry Pi 2 Specs
ARMv7 Processor, BCM2709, 4 cores
DRAM:  944 MiB
## Installing Debian on Pi 2

I've tried two ways to do the initial installation of Debian Linux on a Pi 2:

* [Raspian on R Pi 2](https://github.com/ncareol/embedded-linux/wiki/Installing-Debian-8-on-a-Raspberry-Pi-2-B)
  * Built for ARMv6 (Pi 1) by [raspberrypi.org](https://www.raspberrypi.org/), based on Debian 8
  * However, [ARMv6 vs ARMv7 on Pi 2](http://www.mikronauts.com/raspberry-pi/raspberry-pi-2-raspbian-vs-linero-armv6-vs-armv7/) indicates there isn't much of a disadvantage in running ARMv6 code on ARMv7 hardware.
  * Advantages: works!

* [Debian 8 armhf distribution](https://github.com/ncareol/embedded-linux/wiki/Installing-armhf-Debian-8-on-R-Pi-2)
  * Advantages: You can use packages directly from the Debian distribution. 
  * Disadvantages: crashes in kernel builds, /proc/cpuinfo only lists one processor, one person's hack

As of this writing, I'm suggesting doing an initial Raspbian install. The info about the Debian 8 armhf image is kept for future reference.  I expect that there will be other Debian 8 armhf solutions for Pi 2s.

Yes, the current situation is confusing. We're using a Pi 2 because it can run standard Debian ARMv7 binaries. However, until we can find a stable ARMv7 (_armhf_) bootable image for the Pi 2, we suggest you initially install ARMv6 Raspbian on it, and then install ARMv7, _armhf_ binary packages from Debian.

## Create non-root user
It's wise to use a non-root user instead of doing everything from the root account. Here are commands to add a user named "daq" (or use any account name you want), and add it to the sudo group:

```sh
    addgroup daq
    adduser --ingroup daq daq
    apt-get install sudo
    adduser daq sudo
    
    # If you will be doing NIDAS builds on the Pi, set the user as owner of /opt/nidas
    mkdir /opt/nidas
    chown daq.daq /opt/nidas
```
