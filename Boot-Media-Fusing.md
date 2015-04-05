## Fusing eMMC

Install the odroid-xu-sd-fuser RPM from http://rpm.cottsay.net/odroid-xu/fedora/linux/21/armhfp/

Run the command (as root) `odroid-xu-emmc-fuser /dev/mmcblkX` to write the boot blob to the eMMC's boot partition. Note that you will need to be running a modern kernel which enumerates the boot partitions on an eMMC module. Unfortunately, the 3.4 kernel which is used on the ODROID-XU cannot do this. On the bright side, you don't need to be on an ARM machine at all to do this.

It should also be noted that you can't enumerate boot partitions unless you are accessing the device over a native MMC adapter. If you're unsure, check the device that the SD card is enumerated as. It should be `mmcblkX`, not `sdX`.

## Fusing anything else (particularly SD)

As with eMMC, install the odroid-xu-sd-fuser RPM from http://rpm.cottsay.net/odroid-xu/fedora/linux/21/armhfp/

Run the command `odroid-xu-sd-fuser /dev/mmcblkX`. You can fuse a raw image file without root permissions, but you'll need root to fuse any actual hardware devices.