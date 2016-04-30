![](https://github.com/ninyule/images/blob/master/Recovery02_200.png)

<br>

* [How to recover from booting system with hung function(s)](https://github.com/FiveNinjas/OpenELEC.tv/wiki/Recovery%20options%20-%20when%20Slice%20will%20not%20boot#to-reset-a-system-that-boots-ok-but-functions-hang-eg-network)

* [How to recover from booting system with corrupt library or text](https://github.com/FiveNinjas/OpenELEC.tv/wiki/Recovery%20options%20-%20when%20Slice%20will%20not%20boot#to-reset-a-system-that-boots-ok-but-functions-hang-eg-network)

* [If Slice boots until Slice or Kodi screen](https://github.com/FiveNinjas/OpenELEC.tv/wiki/Recovery%20options%20-%20when%20Slice%20will%20not%20boot#if-slice-boots-to-the-slice-or-kodi-screen-and-then-hangs-or-halts-with-errors-or-boot-results-in-a-flashing-kodi-logo)

* [If Slice does not boot or shows errors at startup](https://github.com/FiveNinjas/OpenELEC.tv/wiki/Recovery%20options%20-%20when%20Slice%20will%20not%20boot#if-slice-refuses-to-boot-at-all-or-shows-errors-immediately-at-startup)

* [If hard drive 'disappears'](https://github.com/FiveNinjas/OpenELEC.tv/wiki/Recovery%20options%20-%20when%20Slice%20will%20not%20boot#if-the-hard-drive-keeps-disappearingbecomes-unmountedmedia-missing)

<br>

####To reset a system that boots OK but function(s) hang (eg. network)

Goto: Setup -- OpenElec settings -- System -- Reset System Settings to defaults (Soft Boot) 

This function deletes the /settings directory but does NOT wipe the recovery information or any media. Any backup files (located in /storage/backup) are also preserved. 

IMPORTANT - use the backup facility weekly - it will save a lot of time! 

VERY IMPORTANT - copy your backup file onto another device! The more drastic recovery options shown below will DELETE the backup file on Slice! 

#### If Slice boots all the way but then hangs or has corrupted text or library

SSH into Slice - see [guide here.](https://github.com/FiveNinjas/OpenELEC.tv/wiki/Transferring%20media%20and%20networking%20Slice) 

Type: 

`cd /storage`

`rm -rf *.*`

Reboot Slice.

#### If Slice boots to the 'Slice' or 'Kodi' screen and then hangs or halts with errors; or boot results in a flashing 'Kodi' logo

Remove power from Slice 

Remove the dongle for the remote from its USB socket 

Plug in a USB keyboard 

Plug in power and press the [shift] key on the keyboard as it boots 

Enter the recovery system - it should show a list of installed operating systems or simply [(Slice stable)] 

Press and hold [Ctrl and Alt] and hit the [F2] key (Fn+F2 keys on Mac keyboards) 

At [recovery login:] type 

`root`

Press [Enter]

At [Password] type

`raspberry`

Press [Enter]`

Type 

`cd /settings`

Press [Enter]

Type (NOTE that each item is preceded with a fullstop/period):

`rm -rf .cache .config .kodi`

Press [Enter]

Type

`sync`

`Press [Enter]` 

IMPORTANT - count to ten! 

Remove power from Slice 

Re-insert power and WAIT FOR BOOT-UP - may take up to 60 seconds! 

If it boots up OK, you can remove the keyboard and re-insert the dongle for the remote 

#### If Slice refuses to boot at all or shows errors immediately at startup

To start the process, the user will need to convert Slice into a 'mass storage device' to access the eMMC drive. The Raspberry Pi team has published [a page here](https://www.raspberrypi.org/documentation/hardware/computemodule/cm-emmc-flashing.md) which contains a Windows installer, as well as instructions if using Cygwin or Linux. 

**Windows users** 

NOTE that if running Windows 8 or 10, the OS will not allow you to install unsigned drivers. The [page here](http://revryl.com/2013/08/06/install-unsigned-drivers/) gives a temporary workaround to allow the eMMC drivers to be installed. 

Download and run the program - this will install the eMMC drivers 

Plug the USB cable into Slice and the computer 

'Safely eject' the Slice hard drive in Windows 

Plug the power adaptor into Slice (keep the USB connected) 

Windows will find the eMMC drivers and (part)install 

Goto Device Manager (use Windows search box if necessary) 

The device (BCM2835) may have a yellow mark next to it 

Right-click on device name 

Click [Properties] 

Click [Driver] tab 

Click [Update Driver] 

Select [Browse my computer] 

Select [Let me pick from a list...] 

Select [Device (BCM2835)] 

Select [Next] 

Select [Close] 

Back out of Device Manager 

In the Windows search box, type: 

`RPiBoot.exe`

Run the program. After a few seconds the eMMC will pop up in Windows as a disk (USB mass storage device). 
You will now be able to access the eMMC as an 'external' drive. Folders such as RECOVERY should be present on the disk. 

Download a copy of NOOBS software [from here.](http://updates.fiveninjas.com/slice/noobs.zip)

Unzip it and copy the files onto the first partition (they should overwrite the files already there) 

IMPORTANT - 'safely eject' the eMMC drive before unplugging! 

Unplug the power cable from Slice 

Disconnect the USB cable from Slice, then reconnect it (this reboots the hard drive) 

Check Slice's hard drive (where media is stored) by right-clicking on its icon 

Select [Properties] 

Select [Tools] tab 

Select [Check] button 

Wait for checking procedure to finish 

If errors found, select [Repair] 

IMPORTANT - 'safely eject' the drive! 

Remove the USB cable from Slice 

Insert power into Slice 

Press the Ninja button on remote (or Shift key on keyboard) 

Select the Stable build 

Follow the on-screen instructions 

Slice should now boot up normally. NOTE - Slice will be back to its 'factory' state. 

#### If the hard drive keeps 'disappearing'/becomes unmounted/media missing

Update to the latest 'stable build' - [click here](https://github.com/FiveNinjas/OpenELEC.tv/wiki/Slice%20hacks%20and%20tweaks) for instructions. 

Power down Slice. 

Plug it into a pc using the USB cable WITHOUT the PSU connected. In Windows, check for and then repair any errors. 

IMPORTANT - 'safely eject' the drive in Windows and then disconnect as usual. 

EXTRA IMPORTANT - 

ALWAYS 'safely eject' the drive after using in Windows; 

ALWAYS [power down] the Slice before removing the PSU. 

**If the above does not work**

Repartition and reformat the drive using NTFS (if Windows). [See here](https://github.com/FiveNinjas/OpenELEC.tv/wiki/%28Slice%29%20prep%20and%20install) for instructions. 
