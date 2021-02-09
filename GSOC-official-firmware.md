Official firmware updates can be examined (as of v1.2) as follows.

# Unpacking the firmware

    % sudo fdisk -l sdcard.img

=>

    Disk sdcard.img: 1 GiB, 1085276160 bytes, 2119680 sectors
    Units: sectors of 1 * 512 = 512 bytes
    Sector size (logical/physical): 512 bytes / 512 bytes
    I/O size (minimum/optimal): 512 bytes / 512 bytes
    Disklabel type: dos
    Disk identifier: 0x00000000
    
    Device      Boot   Start     End Sectors  Size Id Type
    sdcard.img1 *       2048   22527   20480   10M  c W95 FAT32 (LBA)
    sdcard.img2        22528 1071103 1048576  512M 83 Linux
    sdcard.img3      1071104 2119679 1048576  512M  c W95 FAT32 (LBA)

 

Partition 1 contains boot files, based on the ARM U-Boot system

Partition 3 contains a a single file rootfs.tar, which unpacks to a complete Linux filesystem including binaries and config files. Depending on how your your OS mounts the SD card, this may be what you see if you insert the SD card into your computer.

Partition 2, which requires the ability to mount an ext4 filesystem, seems to be another copy (already unpacked) of partition 3.

Partition 2 is operative when booting from the SD card (in other words, during the firmware update process) while the unpacked and copied filesystem from Partition 3 is operative during normal GSOC operation.