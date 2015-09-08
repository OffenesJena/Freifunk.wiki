### OpenWRT - Install

#### Links

- http://wiki.openwrt.org/doc/uci/wireless
- http://downloads.openwrt.org/chaos_calmer/15.05-rc3/x86/geode/packages/base/
- http://wiki.openwrt.org/toh/pcengines/alix
- https://www.sown.org.uk/wiki/ALIX_2C2


#### Additional packages

    opkg install joe mc tcpdump e2fsprogs fdisk resize2fs kmod-usb-storage ethtool git gnupg pciutils sshfs sudo ebtables ebtables-utils kmod-ebtables-watchers haveged iptables-mod-extra kmod-mii kmod-tun

#### Optional packages

    opkg install ecdsautils fastd alfred batctl kmod-batman-adv 

#### Resize CF card

NOTE: Don't do it on the mounted file system. Online resize does not seem to work (at the moment)!

1) Delete the partition and create another one, of the same type (normally primary and type 83 Linux), ***starting at the same sector/block number*** and ending on the last free contiguous sector.

    root@OpenWrt:/# fdisk /dev/sdb

    Command (m for help): p
    Disk /dev/sda: 951.9 MiB, 998129664 bytes, 1949472 sectors
    Units: sectors of 1 * 512 = 512 bytes
    Sector size (logical/physical): 512 bytes / 512 bytes
    I/O size (minimum/optimal): 512 bytes / 512 bytes
    Disklabel type: dos
    Disk identifier: 0x88e0818f
    
    Device     Boot Start    End Sectors Size Id Type
    /dev/sdb1  *      512   8703    8192   4M 83 Linux
    /dev/sdb2        9216 107519   98304  48M 83 Linux

    Command (m for help): n
    Partition type
       p   primary (1 primary, 0 extended, 3 free)
       e   extended (container for logical partitions)
    Select (default p): p
    Partition number (2-4, default 2): 2
    First sector (8704-1949471, default 10240): 9216
    Last sector, +sectors or +size{K,M,G,T,P} (9216-1949471, default 1949471):
    
    Created a new partition 2 of type 'Linux' and of size 947.4 MiB.
    
    Command (m for help): w
    
    The partition table has been altered.
    Calling ioctl() to re-read partition table.

2) Run

    root@OpenWrt:/# fsck.ext2 /dev/sdb2

3) Run

    root@OpenWrt:/# resize2fs /dev/sdb2

3) Re-run fdisk

    root@OpenWrt:/# fdisk /dev/sda
    
    Welcome to fdisk (util-linux 2.25.2).
    Changes will remain in memory only, until you decide to write them.
    Be careful before using the write command.
    
    Command (m for help): p
    Disk /dev/sda: 951.9 MiB, 998129664 bytes, 1949472 sectors
    Units: sectors of 1 * 512 = 512 bytes
    Sector size (logical/physical): 512 bytes / 512 bytes
    I/O size (minimum/optimal): 512 bytes / 512 bytes
    Disklabel type: dos
    Disk identifier: 0x88e0818f
    
    Device     Boot Start     End Sectors   Size Id Type
    /dev/sdb1  *      512    8703    8192     4M 83 Linux
    /dev/sdb2        9216 1949471 1940256 947.4M 83 Linux
    
    Command (m for help):



#### Enable SSH on LAN/WAN

    iptables -A input_wan_rule --protocol tcp --dport 22 --jump ACCEPT

Also add it to /etc/firewall.user


#### Activate WLAN

Remove the following line(s) from /etc/config/wireless

    option disabled 1

Change setting for wlan0/radio0/...

    config wifi-device  radio0
        option country 'DE'

Change setting for wlan1/radio1/...

    config wifi-device  radio1
        option channel  60
        option hwmode   11a
        option country 'DE'
