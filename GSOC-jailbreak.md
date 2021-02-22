Official firmware updates are distributed as an image for a bootable SD card that repartitions and reinstalls everything on the internal storage. (See [GSOC boot sequence](https://github.com/mdubinko/gsoc-contrib/wiki/GSOC-boot-sequence))

Obtaining shell access is a matter of modifying this image to boot to a shell instead of the update script.

Ignoring the 2 DOS partitions (boot, and the one with rootfs.tar) modify the ext4 partition. If you have a Linux machine or VM with direct SD access, you can do this directly on a SD card prepared for the update. Otherwise, you can mount a filesystem into the img file (see https://github.com/mdubinko/gsoc-contrib/wiki/GSOC-official-firmware for instructions) and make changes there, then burn the modified img file to the SD card as usual.

### Modify /usr/local/autologin/auto_login

Comment out:

    #/usr/local/emmc_sources/emmc_install.sh | tee /dev/tty0

Uncomment latter 2 lines here:

    # #######################
    # put a tty on LCD
    /bin/login -f root
    clear

### Modify /etc/inittab

Uncomment last line here

    # Put a shell on the LCD
    # tty0::askfirst:-/bin/sh
    tty0::respawn:-/bin/sh  # without ask

Then get this on a SD card following standard firmware update instructions, insert into GSOC, and power on. You will land on a root prompt.

To access main storage:

    mkdir /mnt/emmc_p2
    mount /dev/mmcblk1p2  /mnt/emmc_p2

TODO: how to modify main storage to boot to shell without SD card