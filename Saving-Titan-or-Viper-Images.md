## Titan Flash Layout

From the RedBoot prompt, you can display the contents of the on-board flash:

    RedBoot> fis list
    Name              FLASH addr  Mem addr    Length      Entry point
    RedBoot           0x00000000  0x00000000  0x00040000  0x00000000
    filesystem        0x00040000  0x00000000 0x01FA0000  0x00000000
    FIS directory     0x01FE0000  0x00000000  0x0001F000  0x00000000
    RedBoot config    0x01FFF000  0x00000000  0x00001000  0x00000000

Once Linux is booted, the flash is accessible with the following device names:

Name | Length (bytes) | Length (sector=128 KiB) | Linux Device
---|---|---|---
RedBoot | 0x40000 = 262144 | 2 | /dev/mtdblock0
Linux root filesystem | 0x1FA0000 = 33161216 | 253 | /dev/mtdblock1
FIS directory | 0x1F000 = 126976 | 1* (includes Redboot config) | /dev/mtdblock2
RedBoot config | 0x1000 = 4096 |  | /dev/mtdblock3

## Saving Titan Flash Image to Another System
These examples assume the Titan and the other system are networked.

### Save Image of JFFS2 flash file system
To save the image of the JFFS2 file system on the flash, do the following. On the other Unix system, run netcat, in this example listening on TCP port 31000:

    nc -l 31000 > titan_deb8_root_$(date +%Y%m%d).img
On a titan, use dd and nc to copy the image to the socket on the remote host (192.168.0.10 in this example). Device /dev/mtdblock1 points to the Linux root partition. Using the character device, /dev/mtd1, gives identical results.

    sync; dd if=/dev/mtdblock1 bs=128K count=253 | nc 192.168.0.10 31000

### Save Titan FIS and RedBoot Config
On the other Unix system:

    nc -l 31000 > titan_fis_rb_$(date +%Y%m%d).img
On the titan:

    sync; { dd if=/dev/mtdblock2 bs=126976 count=1;
        dd if=/dev/mtdblock3 bs=4096 count=1 
    } | nc 192.168.0.10 31000

### Save All of Titan Flash
You cannot read across flash partitions with the /dev/mtdblockN or /dev/mtdN devices. So, to save the entire flash to an image read the individual partitions in sequence.

On the Unix server:

    nc -l 31000 > titan_deb8_all_$(date +%Y%m%d).img 
On the Titan:

    sync; { dd if=/dev/mtdblock0 bs=128K count=2;
        dd if=/dev/mtdblock1 bs=128K count=253;
        dd if=/dev/mtdblock2 bs=126976 count=1;
        dd if=/dev/mtdblock3 bs=4096 count=1 
    } | nc 192.168.0.10 31000

## Viper Flash Layout

RedBoot is on a separate boot ROM, so there are just 3 partitions on the flash:

    RedBoot> fis list
    Name              FLASH addr  Mem addr    Length      Entry point
    FIS directory     0x00000000  0x00000000  0x0001F000  0x00000000
    RedBoot config    0x0001F000  0x00000000  0x00001000  0x00000000
    filesystem       00020000  0x00000000  0x01FE0000  0x00000000

Name | Length (bytes) | Length (sector=128 KiB) | Linux Device
---|---|---|---
FIS directory | 0x1F000 = 126976 | 1* (includes Redboot config) | /dev/mtdblock0
RedBoot config | 0x1000 = 4096 |  | /dev/mtdblock1
Linux root filesystem | 0x1FE0000 = 33423360 | 255 | /dev/mtdblock2

## Saving Viper Flash Image to Another System
### Save Image of JFFS2 flash file system
On other system:

    nc -l 31000 > viper_deb8_root_$(date +%Y%m%d).img

On Viper:

    sync; dd if=/dev/mtdblock2 bs=128K count=255 | nc 192.168.0.10 31000

### Save Viper FIS and RedBoot Config
On the other Unix system:

    nc -l 31000 > viper_fis_rb_$(date +%Y%m%d).img
On the Viper:

    sync; { dd if=/dev/mtdblock0 bs=126976 count=1;
        dd if=/dev/mtdblock1 bs=4096 count=1 
    } | nc 192.168.0.10 31000
### Save All of Viper Flash
On the Unix server:

    nc -l 31000 > viper_deb8_all_$(date +%Y%m%d).img 
On the Viper:

    sync; { 
        dd if=/dev/mtdblock0 bs=126976 count=1;
        dd if=/dev/mtdblock1 bs=4096 count=1;
        dd if=/dev/mtdblock2 bs=128K count=255;
    } | nc 192.168.0.10 31000