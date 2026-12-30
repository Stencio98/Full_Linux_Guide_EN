# WHY USE VENTOY
Ventoy is useful because you install it on a USB drive once, then simply copy ISO files onto it—no need to reformat the drive or create a new bootable USB each time.

Benefits include:

* Keeping several operating systems or recovery tools on one USB
* Choosing which ISO to boot from a menu
* Replacing or adding ISOs by copying files
* Keeping ordinary files on the same drive

For just one ISO that you rarely change, a standard bootable USB may be simpler. Ventoy can also require extra steps for Secure Boot on some computers.

# ISSUE INSTALLATION LINUX MINT WITH OLD PC (not tested yet, solved installing ubuntu instead)

On some older PCs, it’s possible that Mint ISOs aren’t detected at startup, whereas Ubuntu ISOs are; could Ventoy "solve" this issue with the Mint ISO not being recognized?
Yes, it is possible. Ventoy boots ISO files via its own menu and can bypass firmware compatibility issues that might otherwise prevent a Mint ISO from booting directly—for instance, issues related to UEFI/Legacy modes or bootloader handling.

However, there is no guarantee: if the PC has very old or incompatible firmware, Mint still might not boot. Try the following:
* update Ventoy and verify the ISO's hash;
* ensure you are using the correct boot mode (Legacy/CSM or UEFI) for your PC;
* disable Secure Boot, if enabled;
* try a version of Mint better suited for older hardware.

If an Ubuntu ISO boots from the same medium, the issue might be specific to the particular version or edition of Mint you are using.

• Internal ISO Partition Table: In recent versions, Ubuntu and Linux Mint package their ISO images slightly differently. Some Ubuntu versions use a layout (GPT with a visible ESP partition) that certain BIOS/UEFI systems handle better, whereas Linux Mint’s "isohybrid" image can confuse more finicky firmware when written "as-is" (using `dd` mode).

• USB Writing Method: The outcome varies depending on the software used—such as Rufus, BalenaEtcher, or the Ubuntu Startup Disk Creator. When using Rufus in "ISO mode," it creates a standard FAT32 partition table that is highly compatible with older PCs; in "DD mode" (or when using Etcher), it copies the raw Mint image, which some BIOS systems may fail to recognize as bootable.

• UEFI Certificates: Both distributions use a Microsoft-signed "shim" bootloader. However, at times—particularly during version transitions—Ubuntu’s signature may be more readily recognized or better handled by a motherboard’s firmware compared to Mint’s. This can cause the PC to hide the USB drive from the boot menu until Secure Boot is disabled.

• Some "transitional" PCs (manufactured between 2011 and 2015) feature incomplete UEFI implementations. It is possible for such a system to detect an Ubuntu USB drive in UEFI mode, while only recognizing a Mint USB drive if Legacy/CSM support is enabled in the BIOS (or vice versa).
