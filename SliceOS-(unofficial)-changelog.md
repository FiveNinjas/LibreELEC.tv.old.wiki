#### Stable build updates/changes (UPDATED 12/12/15)

_For debugging only:_

Added dmesg output to the paste output.

_Bugfix:_

Ensure LEDs are zeroed out at end, except for the QUIT sequence.


**Updated 24/11/15:**

_Fixes:_

Shutdown script now puts hard drive in 'standby' not 'sleep' mode.


**Updates from 22/10/15 up to 19/11/15:**

_OS updates:_

Now using Kodi 15.2 Isengard and OpenELEC 6.0.

_Patches:_

1. For CS4265 driver (the Cirrus DAC audio chip) to remove input definition which clashes with S/PDIF control.

2. exFAT drivers patched to 1.2.2 to include fix for more reliable filesystems.

_Additional functions:_

1. An LED shutdown sequence to allow users to 100% safely remove power.

2. Added option to allow selection of build type in [OpenELEC settings} -> [System] -> [Update type]. Enables switching between builds without having to reboot to NOOBS.

3. Option to disable LIRC module - Slice will then ignore IR key presses from another remote.

_Fixes:_

1. Fixed issue where [Fast Forward] and [Rewind] went to [Pause] while seeking; the Kodi player will now go to [Play]. 