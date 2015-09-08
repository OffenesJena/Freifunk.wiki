## Writing filesystem images onto CF cards using Mac OS X

To show all devices...

    $ diskutil list
    /dev/disk0
       #:                       TYPE NAME                    SIZE       IDENTIFIER
       0:      GUID_partition_scheme                        *121.3 GB   disk0
       1:                        EFI EFI                     209.7 MB   disk0s1
       2:                  Apple_HFS Macintosh HD            120.5 GB   disk0s2
       3:                 Apple_Boot Recovery HD             650.0 MB   disk0s3
    /dev/disk1
       #:                       TYPE NAME                    SIZE       IDENTIFIER
       0:     FDisk_partition_scheme                        *998.1 MB   disk1
       1:                 DOS_FAT_16 KINGSTON                997.6 MB   disk1s1


Unmount the CF card...

    $ diskutil unmountDisk /dev/disk1

Download and ungzip OpenWRT image...

    wget http://downloads.openwrt.org/chaos_calmer/15.05-rc3/x86/geode/openwrt-15.05-rc3-x86-geode-combined-ext4.img.gz
    gzip -d openwrt-15.05-rc3-x86-geode-combined-ext4.img.gz

Copy OpenWRT image on CF card...

    $ sudo dd if=openwrt-15.05-rc3-x86-geode-combined-ext4.img.gz  of=/dev/disk1
