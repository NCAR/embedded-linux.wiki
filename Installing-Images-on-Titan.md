## Titan
The following assumes tftpboot is setup on a server (192.168.0.10) that is reachable from the Titan, and the image is installed in the tftpboot directory.

With a terminal emulation program (minicom, hyperterm) connected to the Titan console (115200,N,8,1), boot the titan and interrupt the boot with ctrl-C to get the RedBoot prompt:

    ip_address -l 192.168.0.64 -h 192.168.0.10
    load -r -b %{FREEMEMLO} titan_fis_rb_20160308.img
    # load should be very quick
    fis write -f 0x01fe0000 -l 0x20000 -b %{FREEMEMLO}

    ip_address -l 192.168.0.64 -h 192.168.0.10
    load -r -b %{FREEMEMLO} titan_deb8_root_20160308.img          
    # load takes about a minute
    fis write -f 0x40000 -l 0x01FA0000 -b %{FREEMEMLO}
    reset
