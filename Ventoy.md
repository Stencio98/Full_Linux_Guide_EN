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
