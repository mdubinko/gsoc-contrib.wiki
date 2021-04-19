See also https://docs.embeddedarm.com/U-boot_commands

FW 1.3

    => version
    U-Boot 2020.01-rc1 (Dec 21 2020 - 15:29:39 +0800) Allwinner Technology
    
    arm-buildroot-linux-gnueabihf-gcc.br_real (Buildroot 2020.02-rc3) 8.3.0
    GNU ld (GNU Binutils) 2.32
    
    => help
    ?         - alias for 'help'
    base      - print or set address offset
    bdinfo    - print Board Info structure
    blkcache  - block cache diagnostics and control
    boot      - boot default, i.e., run 'bootcmd'
    bootd     - boot default, i.e., run 'bootcmd'
    bootefi   - Boots an EFI payload from memory
    bootelf   - Boot from an ELF image in memory
    bootm     - boot application image from memory
    bootp     - boot image via network using BOOTP/TFTP protocol
    bootvx    - Boot vxWorks from an ELF image
    bootz     - boot Linux zImage image from memory
    clrlogo   - fill the boot logo area with black
    cmp       - memory compare
    coninfo   - print console devices and information
    cp        - memory copy
    crc32     - checksum calculation
    dhcp      - boot image via network using DHCP/TFTP protocol
    dm        - Driver model low level access
    echo      - echo args to console
    editenv   - edit environment variable
    env       - environment handling commands
    exit      - exit script
    ext2load  - load binary file from a Ext2 filesystem
    ext2ls    - list files in a directory (default /)
    ext4load  - load binary file from a Ext4 filesystem
    ext4ls    - list files in a directory (default /)
    ext4size  - determine a file's size
    false     - do nothing, unsuccessfully
    fatinfo   - print information about filesystem
    fatload   - load binary file from a dos filesystem
    fatls     - list files in a directory (default /)
    fatmkdir  - create a directory
    fatrm     - delete a file
    fatsize   - determine a file's size
    fatwrite  - write file into a dos filesystem
    fdt       - flattened device tree utility commands
    fstype    - Look up a filesystem type
    go        - start application at address 'addr'
    gpio      - query and control gpio pins
    gpt       - GUID Partition Table
    help      - print command description/usage
    i2c       - I2C sub-system
    iminfo    - print header information for application image
    imxtract  - extract a part of a multi-image
    itest     - return true/false on integer compare
    ln        - Create a symbolic link
    load      - load binary file from a filesystem
    loadb     - load binary file over serial line (kermit mode)
    loads     - load S-Record file over serial line
    loadx     - load binary file over serial line (xmodem mode)
    loady     - load binary file over serial line (ymodem mode)
    loop      - infinite loop on address range
    ls        - list files in a directory (default /)
    md        - memory display
    mdio      - MDIO utility commands
    mii       - MII utility commands
    mm        - memory modify (auto-incrementing address)
    mmc       - MMC sub system
    mmcinfo   - display MMC info
    mw        - memory write (fill)
    nfs       - boot image via network using NFS protocol
    nm        - memory modify (constant address)
    part      - disk partition related commands
    ping      - send ICMP ECHO_REQUEST to network host
    poweroff  - Perform POWEROFF of the device
    printenv  - print environment variables
    pxe       - commands to get and boot from pxe files
    random    - fill memory with random pattern
    reset     - Perform RESET of the CPU
    run       - run commands in an environment variable
    save      - save file to a filesystem
    saveenv   - save environment variables to persistent storage
    scsi      - SCSI sub-system
    scsiboot  - boot from SCSI device
    setenv    - set environment variables
    setexpr   - set environment variable as the result of eval expression
    showvar   - print local hushshell variables
    size      - determine a file's size
    sleep     - delay execution for some time
    source    - run script from memory
    sysboot   - command to get and boot from syslinux files
    test      - minimal test like /bin/sh
    tftpboot  - boot image via network using TFTP protocol
    true      - do nothing, successfully
    usb       - USB sub-system
    usbboot   - boot from USB device
    version   - print monitor, compiler and linker version
    
    => bdinfo
    arch_number = 0x100010bb
    boot_params = 0x40000100
    DRAM bank   = 0x00000000
    -> start    = 0x40000000
    -> size     = 0x40000000
    baudrate    = 115200 bps
    TLB addr    = 0x7eff0000
    relocaddr   = 0x7ef78000
    reloc off   = 0x34f78000
    irq_sp      = 0x7af4fee0
    sp start    = 0x7af4fed0
    FB base     = 0x7fda8000
    Early malloc usage: 1a8 / 400
    fdt_blob    = 0x7af4fef8
    
    => coninfo
    List of available devices:
    serial@1c28000 00000007 IO 
    vga      00000002 .O stdout stderr 
    serial   00000003 IO stdin 
    nulldev  00000003 IO 
    
    => printenv
    arch=arm
    baudrate=115200
    board=sunxi
    board_name=sunxi
    boot_a_script=load ${devtype} ${devnum}:${distro_bootpart} ${scriptaddr} ${prefix}${script}; source ${scriptaddr}
    boot_efi_binary=if fdt addr ${fdt_addr_r}; then bootefi bootmgr ${fdt_addr_r};else bootefi bootmgr ${fdtcontroladdr};fi;load ${devtype} ${devnum}:${distro_bootpart} ${kernel_addr_r} efi/boot/bootarm.efi; if fdt addr ${fdt_addr_r}; then bootefi ${kernel_addr_r} ${fdt_addr_r};else bootefi ${kernel_addr_r} ${fdtcontroladdr};fi
    boot_extlinux=sysboot ${devtype} ${devnum}:${distro_bootpart} any ${scriptaddr} ${prefix}${boot_syslinux_conf}
    boot_net_usb_start=usb start
    boot_prefixes=/ /boot/
    boot_script_dhcp=boot.scr.uimg
    boot_scripts=boot.scr.uimg boot.scr
    boot_syslinux_conf=extlinux/extlinux.conf
    boot_targets=fel mmc_auto scsi0 usb0 pxe dhcp 
    bootcmd=run distro_bootcmd
    bootcmd_dhcp=run boot_net_usb_start; if dhcp ${scriptaddr} ${boot_script_dhcp}; then source ${scriptaddr}; fi;setenv efi_fdtfile ${fdtfile}; if test -z "${fdtfile}" -a -n "${soc}"; then setenv efi_fdtfile ${soc}-${board}${boardver}.dtb; fi; setenv efi_old_vci ${bootp_vci};setenv efi_old_arch ${bootp_arch};setenv bootp_vci PXEClient:Arch:00010:UNDI:003000;setenv bootp_arch 0xa;if dhcp ${kernel_addr_r}; then tftpboot ${fdt_addr_r} dtb/${efi_fdtfile};if fdt addr ${fdt_addr_r}; then bootefi ${kernel_addr_r} ${fdt_addr_r}; else bootefi ${kernel_addr_r} ${fdtcontroladdr};fi;fi;setenv bootp_vci ${efi_old_vci};setenv bootp_arch ${efi_old_arch};setenv efi_fdtfile;setenv efi_old_arch;setenv efi_old_vci;
    bootcmd_fel=if test -n ${fel_booted} && test -n ${fel_scriptaddr}; then echo '(FEL boot)'; source ${fel_scriptaddr}; fi
    bootcmd_mmc0=devnum=0; run mmc_boot
    bootcmd_mmc1=devnum=1; run mmc_boot
    bootcmd_mmc_auto=if test ${mmc_bootdev} -eq 1; then run bootcmd_mmc1; run bootcmd_mmc0; elif test ${mmc_bootdev} -eq 0; then run bootcmd_mmc0; run bootcmd_mmc1; fi
    bootcmd_pxe=run boot_net_usb_start; dhcp; if pxe get; then pxe boot; fi
    bootcmd_scsi0=devnum=0; run scsi_boot
    bootcmd_usb0=devnum=0; run usb_boot
    bootdelay=2
    bootm_size=0xa000000
    console=ttyS0,115200
    cpu=armv7
    dfu_alt_info_ram=kernel ram 0x42000000 0x1000000;fdt ram 0x43000000 0x100000;ramdisk ram 0x43300000 0x4000000
    distro_bootcmd=scsi_need_init=; for target in ${boot_targets}; do run bootcmd_${target}; done
    efi_dtb_prefixes=/ /dtb/ /dtb/current/
    ethaddr=02:98:0a:42:25:72
    fdt_addr_r=0x43000000
    fdtcontroladdr=7af4fef8
    fdtfile=xiegu-a20-gsoc.dtb
    kernel_addr_r=0x42000000
    load_efi_dtb=load ${devtype} ${devnum}:${distro_bootpart} ${fdt_addr_r} ${prefix}${efi_fdtfile}
    mmc_boot=if mmc dev ${devnum}; then devtype=mmc; run scan_dev_for_boot_part; fi
    mmc_bootdev=1
    partitions=name=loader1,start=8k,size=32k,uuid=${uuid_gpt_loader1};name=loader2,size=984k,uuid=${uuid_gpt_loader2};name=esp,size=128M,bootable,uuid=${uuid_gpt_esp};name=system,size=-,uuid=${uuid_gpt_system};
    preboot=usb start
    pxefile_addr_r=0x43200000
    ramdisk_addr_r=0x43300000
    scan_dev_for_boot=echo Scanning ${devtype} ${devnum}:${distro_bootpart}...; for prefix in ${boot_prefixes}; do run scan_dev_for_extlinux; run scan_dev_for_scripts; done;run scan_dev_for_efi;
    scan_dev_for_boot_part=part list ${devtype} ${devnum} -bootable devplist; env exists devplist || setenv devplist 1; for distro_bootpart in ${devplist}; do if fstype ${devtype} ${devnum}:${distro_bootpart} bootfstype; then run scan_dev_for_boot; fi; done; setenv devplist
    scan_dev_for_efi=setenv efi_fdtfile ${fdtfile}; if test -z "${fdtfile}" -a -n "${soc}"; then setenv efi_fdtfile ${soc}-${board}${boardver}.dtb; fi; for prefix in ${efi_dtb_prefixes}; do if test -e ${devtype} ${devnum}:${distro_bootpart} ${prefix}${efi_fdtfile}; then run load_efi_dtb; fi;done;if test -e ${devtype} ${devnum}:${distro_bootpart} efi/boot/bootarm.efi; then echo Found EFI removable media binary efi/boot/bootarm.efi; run boot_efi_binary; echo EFI LOAD FAILED: continuing...; fi; setenv efi_fdtfile
    scan_dev_for_extlinux=if test -e ${devtype} ${devnum}:${distro_bootpart} ${prefix}${boot_syslinux_conf}; then echo Found ${prefix}${boot_syslinux_conf}; run boot_extlinux; echo SCRIPT FAILED: continuing...; fi
    scan_dev_for_scripts=for script in ${boot_scripts}; do if test -e ${devtype} ${devnum}:${distro_bootpart} ${prefix}${script}; then echo Found U-Boot script ${prefix}${script}; run boot_a_script; echo SCRIPT FAILED: continuing...; fi; done
    scriptaddr=0x43100000
    scsi_boot=run scsi_init; if scsi dev ${devnum}; then devtype=scsi; run scan_dev_for_boot_part; fi
    scsi_init=if ${scsi_need_init}; then scsi_need_init=false; scsi scan; fi
    serial#=165166980a422572
    soc=sunxi
    stderr=serial,vga
    stdin=serial,usbkbd
    stdout=serial,vga
    usb_boot=usb start; if usb dev ${devnum}; then devtype=usb; run scan_dev_for_boot_part; fi
    uuid_gpt_esp=c12a7328-f81f-11d2-ba4b-00a0c93ec93b
    uuid_gpt_system=69dad710-2ce4-4e3c-b16c-21a1d49abed3
    
    Environment size: 4846/131068 bytes
    
    => mmcinfo
    MMC: no card present
    
    => usb start
    starting USB...
    Bus usb@1c14000: USB EHCI 1.00
    Bus usb@1c14400: USB OHCI 1.0
    Bus usb@1c1c000: USB EHCI 1.00
    Bus usb@1c1c400: USB OHCI 1.0
    scanning bus usb@1c14000 for devices... 1 USB Device(s) found
    scanning bus usb@1c14400 for devices... 1 USB Device(s) found
    scanning bus usb@1c1c000 for devices... 1 USB Device(s) found
    scanning bus usb@1c1c400 for devices... 2 USB Device(s) found
           scanning usb for storage devices... 0 Storage Device(s) found
    
    => usb info
         - Alternate Setting 0, Endpoints: 1
         - Class Hub
         - Endpoint 1 In Interrupt MaxPacket 8 Interval 255ms
    
    1: Hub,  USB Revision 1.10
     -  U-Boot Root Hub 
     - Class: Hub
     - PacketSize: 8  Configurations: 1
     - Vendor: 0x0000  Product 0x0000 Version 0.0
       Configuration: 1
       - Interfaces: 1 Self Powered 0mA
         Interface: 0
         - Alternate Setting 0, Endpoints: 1
         - Class Hub
         - Endpoint 1 In Interrupt MaxPacket 2 Interval 255ms
    
    1: Hub,  USB Revision 2.0
     - u-boot EHCI Host Controller 
     - Class: Hub
     - PacketSize: 64  Configurations: 1
     - Vendor: 0x0000  Product 0x0000 Version 1.0
       Configuration: 1
       - Interfaces: 1 Self Powered 0mA
         Interface: 0
         - Alternate Setting 0, Endpoints: 1
         - Class Hub
         - Endpoint 1 In Interrupt MaxPacket 8 Interval 255ms
    
    1: Hub,  USB Revision 1.10
     -  U-Boot Root Hub 
     - Class: Hub
     - PacketSize: 8  Configurations: 1
     - Vendor: 0x0000  Product 0x0000 Version 0.0
       Configuration: 1
       - Interfaces: 1 Self Powered 0mA
         Interface: 0
         - Alternate Setting 0, Endpoints: 1
         - Class Hub
         - Endpoint 1 In Interrupt MaxPacket 2 Interval 255ms
    
    2: Human Interface,  USB Revision 1.10
     - Key Tronic Keytronic USB Keyboard 
     - Class: (from Interface) Human Interface
     - PacketSize: 8  Configurations: 1
     - Vendor: 0x03f9  Product 0x0100 Version 1.2
       Configuration: 1
       - Interfaces: 1 Bus Powered Remote Wakeup 100mA
         Interface: 0
         - Alternate Setting 0, Endpoints: 1
         - Class Human Interface, Subclass: Boot Keyboard
         - String: "ic?Keytronic USB Keyboard?1234???????????????????????©"
         - Endpoint 1 In Interrupt MaxPacket 8 Interval 10ms
    
    => poweroff
