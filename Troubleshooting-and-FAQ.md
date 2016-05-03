![](https://github.com/ninyule/images/blob/master/Faq_200.png)

<br>

* [Slice will not boot](https://github.com/FiveNinjas/OpenELEC.tv/wiki/Troubleshooting%20and%20FAQ#slice-will-not-boot)

* [Slice software](https://github.com/FiveNinjas/OpenELEC.tv/wiki/Troubleshooting%20and%20FAQ#slice-softwarekodiopenelec)

* [Slice hardware](https://github.com/FiveNinjas/OpenELEC.tv/wiki/Troubleshooting%20and%20FAQ#slice-hardware)

* [Network](https://github.com/FiveNinjas/OpenELEC.tv/wiki/Troubleshooting%20and%20FAQ#network)

* [Hard drive](https://github.com/FiveNinjas/OpenELEC.tv/wiki/Troubleshooting%20and%20FAQ#hard-drive)

* [Video/Movies/TV](https://github.com/FiveNinjas/OpenELEC.tv/wiki/Troubleshooting%20and%20FAQ#videomoviestv)

* [Audio and Music](https://github.com/FiveNinjas/OpenELEC.tv/wiki/Troubleshooting%20and%20FAQ#audiomusic)

* [Windows issues](https://github.com/FiveNinjas/OpenELEC.tv/wiki/Troubleshooting%20and%20FAQ#windows-issues)

<br>

#### Slice will not boot

Follow the relevant procedure shown in the [Recovery Options section.](https://github.com/FiveNinjas/OpenELEC.tv/wiki/Recovery%20options%20-%20when%20Slice%20will%20not%20boot)

#### Slice software/Kodi/OpenElec 

**I can’t see many of the settings you mention.** 

Enable [Expert] mode in any [Setup] menu at the bottom left of screen. 

**Can I add/replace Slice's skin font?** 

There is currently (July 2015) no method available within Slice. However, Slice Forum member tsonix has created an add-on to do this. Go to [the Hacks and Tweaks section.](https://github.com/FiveNinjas/OpenELEC.tv/wiki/Slice%20hacks%20and%20tweaks) 

**The current font doesn't support character sets from other languages** 

The question above re fonts refers. Go to [the Hacks and Tweaks section.](https://github.com/FiveNinjas/OpenELEC.tv/wiki/Slice%20hacks%20and%20tweaks) 

#### Slice hardware

**When will a Compute Module 3 be available, and will it be compatible with my Slice?**

Yes, FiveNinjas plan to sell a compatible version which can just be slotted into your Slice. Its availability is unknown (written April 2016).

**Where can I purchase an additional replacement PSU?** 

The Slice PSU has been specially commissioned by the FiveNinjas. They have said that they will be selling it as a spare in the Shop, but there are no details at present (written April 2016). It is a fairly specialist item, being 5V and 3A. The tip diameter is 5.5mm (outer) and 2.5mm (inner). 

**What is the point of a dual USB cable anyway?** 

The secondary (thinner) plug supplies extra power from your PC to the Slice drive. NOTE - plugging both into the computer provides the extra power needed to ensure trouble-free extended copy sessions. 

**Can I remap the buttons on my Slice remote?** 

Yes, you can! There is an official add-on which provides the ability to change button function. [Click here](http://kodi.wiki/view/Add-on:Keymap_Editor) for more details. 

**Help! My remote has stopped working already!** 

Check that the battery has not expired – some users have already discovered that the battery is flat after a long journey squashed in a suitcase! The battery is a standard CR2032 coin type. 

If replacing the battery does not work, remove and replace it several times (possible reset issue).

Forum member _Choccer118_ has also had success by pressing and holding the top-left button for 3 seconds.

**My TV remote is interfering with the Slice controls** 

A fix is being worked on (Nov 2015) - in the meantime the IR can be disabled by using SSH and typing: 

`killall lircd`

**Slice freezes or shuts off when the TV is switched off** 

Go to: Setup -- OpenELEC settings -- System -- disable IR 

**I can’t get my external USB DVD or Blu-Ray drive to work in Slice** 

Try operating the drive with an external PSU. If this does not cure the problem, the FiveNinjas have stated that the implementation of external disc drives is still 'a bit buggy'. 

**I can’t get the optical-out sound to work** 

Firstly, audio through the 3.5mm jack is STEREO only. 

Select: Setup -- XBMC Settings -- System -- Audio output 

Select [Audio output device] 

From the drop-down list, select [ALSA....] 

**Thanks, that works but the audio is very distorted!** 

The default volume level may be too high – plug in a USB keyboard and use the +/- keys to adjust. The volume can also be adjusted through the web interface – [see the Transferring Media section.](https://github.com/FiveNinjas/OpenELEC.tv/wiki/Transferring%20media%20and%20networking%20Slice) 

**The LED system is a bit feeble, and does not seem to be working properly** 

It isn’t! The FiveNinjas have acknowledged this is still a ‘work in progress’. The promised web app to make LED patterns is also awaited. 

Some of the LEDs are staying on all the time... 

Select: Setup -- XBMC Settings -- System -- Audio output 

Select [Audio output device] 

Ensure that [Pi audio] is NOT selected. [Pi HDMI] and [ALSA] are the only valid options for Slice. 

**The clock date and/or time are not set correctly, and keep drifting** 

First ensure that the region settings are correct here: 

Goto: Setup -- XBMC Settings -- Appearance -- International 

Then add a Time Server as follows: 

Goto: Setup-- OpenElec settings -- Network-- Timeserver and insert 'pool.ntp.org' (without quotes) 

If the issue persists, update to a build after mid-August 2015. [See here](https://github.com/FiveNinjas/OpenELEC.tv/wiki/Slice%20hacks%20and%20tweaks) for how to do this. 

If it still (!) persists, SSH [(guide here)](https://github.com/FiveNinjas/OpenELEC.tv/wiki/Transferring-media-and-networking-Slice) into Slice and access the file named 'autostart.sh'. This is located in the /storage/.config folder (note the dot). 

Delete the following lines: 

`!/bin/bash`

`echo pcf8523 0x68 ] /sys/class/i2c-dev/i2c-0/device/new_device`

`hwclock -s`

Reboot Slice. 

#### Network

**The WiFi connection doesn’t work** 

[See Prep and Install section](https://github.com/FiveNinjas/OpenELEC.tv/wiki/%28Slice%29-Prep-and-install) to enable WiFi. 

**Slice keeps disappearing from the Network in Windows Explorer** 

Click the Start Button 

In the search box, type: 

`\\slice`

Slice appears in a new window. The user can now assign the Slice hard drive to a drive letter: 

Right-click on the drive's Volume Name 

Select [Map Network Drive...] 

Select the required letter 

Click [Finish] 

That will keep the drive permanently visible in Windows Explorer. 

#### Hard drive

**Slice and/or my PC can’t see the hard drive** 

You need to partition and format your drive first. [See Prep and Install section.](https://github.com/FiveNinjas/OpenELEC.tv/wiki/%28Slice%29-Prep-and-install) 

**I have been running Slice for a while, and the drive has disappeared!** 

Connect the drive to your pc (Windows) using the USB cable. Now check the drive for errors and repair (right-click on drive icon/Properties/Tools/[Check]). A useful discipline is to ALWAYS 'safely eject' the drive in Windows before disconnecting. 

**The hard drive is spinning 24/7, and never powers down** 

This is a known issue – it is unknown when (or if) this can be resolved. This behaviour should not cause any problems. Some users report successful spindowns with the 'hdparm' function - [see Hacks and Tweaks section](https://github.com/FiveNinjas/OpenELEC.tv/wiki/Slice-hacks-and-tweaks) to install a timed spin-down of the hard drive. 

**Can I use an SSD SATA drive in my Slice?** 

Some SSDs work fine, others appear not to. Some users suspect that there may be a power supply issue with some drives, but this has not yet been verified. 

**When I connect my Slice to my PC, Windows asks for drivers** 

Check that the Slice PSU is UNPLUGGED. Connecting both the PSU and the USB cable to Slice only confuses Windows! When Slice is connected using the USB cable only, it is ‘seen’ by Windows as a normal external USB drive. 

#### Video/Movies/TV

Some of the menu text is cut off on the screen! 

Work through [the Video and Audio Setup section.](https://github.com/FiveNinjas/OpenELEC.tv/wiki/Slice-video-and-audio-setup) 

**Playback of some video files is choppy or laggy** 

Select: Setup -- XBMC Settings -- System -- Video output -- Playback 

Tick [Adjust display rate to match video] 

Tick [Sync playback to display] 

Restart Slice by selecting Power -- Reboot. 

**That helped a bit, but it's still not right...** 

Select: Setup -- XBMC Settings -- Videos -- Acceleration 

Untick [Allow hardware acceleration (OMXPlayer)] 

Restart Slice by selecting Power -- Reboot.

A bug has been identified in OpenElec that was causing this problem. The Ninjas are currently working on introducing the fix into a build of the SliceOS (written May 2015). 

**What is the correct format for naming TV shows?** 

[Seer Prep and Install section.](https://github.com/FiveNinjas/OpenELEC.tv/wiki/%28Slice%29-Prep-and-install) 

**Subtitles appear under every film I try to play!** 

To turn off subs, click [OK] on remote, select [Audio] (speaker icon), and untick [Enable subtitles]. 

To turn off for all movies, select [Set as default for all videos] at the bottom. 

**How do I rip my video collection into digital media files?** 

It is still illegal in many countries (including the UK and Ireland) to break a disc's copy protection; this covers the vast majority of DVD and Blu-Ray discs. In reality, no-one has, or is likely to be prosecuted for converting their own discs into another format, providing it is for their own use only. 

Ripping is a two-step process, involving [the use of MakeMKV](http://www.makemkv.com/) and [Handbrake](https://handbrake.fr/). Both are free, although MakeMKV requires the monthly renewal of a beta key - this can be found in the software's forum area in the News section. For a detailed user-friendly explanation of the process, there is a handy [Lifehacker guide here.](http://lifehacker.com/5559007/the-hassle-free-guide-to-ripping-your-blu-ray-collection) 

**All the movie entries have disappeared from the Movies Library!** 

Select [Files] 

Select Volume Name of your hard drive 

Select the [Movies] folder 

Click the Ninja button (top-right on remote) 

Select [Change content] 

Select [None] 

Select [OK] 

Popup asks for confirmation that the contents will be removed 

Click [Yes] 

Navigate out and then repeat the process, setting the content to [Movies]. 

Clean the library of redundant files as [described in this section.](https://github.com/FiveNinjas/OpenELEC.tv/wiki/Setting-up-Slice-media-libraries) 

If this process does not work, the user can do a full delete of the database file itself: 

(Windows Network) goto /Userdata/Database 

Select the movie database file, eg. 'MyVideos90' 

Delete the file 

Reboot Slice 

Scrape Movies again as shown above. 

#### Audio/Music

**I am not getting 5.1 audio through my receiver when I play 5.1 movies** 

See [5.1 passthrough] in [the Video and Audio Setup section.](https://github.com/FiveNinjas/OpenELEC.tv/wiki/Slice-video-and-audio-setup)

**I can’t hear any sound at all when I play a movie through my receiver** 

Work through the [Video and Audio Setup section](https://github.com/FiveNinjas/OpenELEC.tv/wiki/Slice-video-and-audio-setup)on how to enable AC3/DTS 5.1 audio. 

**I can’t hear any sound at all and a red bar has appeared at the bottom of the Slice screen** 

Select [Power] from the home menu and then click [Unmute]. 

**I can’t hear any sound when I play a movie via my pc’s HDMI monitor** 

Click OK on remote, select [Audio] (speaker icon) and untick [Enable passthrough]. Don’t forget to change it back when you move your Slice back to the lounge! 

#### Windows issues

**The USB connection to Slice goes to sleep when copying a lot of files (Windows only)** 

In Windows 7, go to Control Panel/Power Settings/Advanced Power Settings 

Set ‘disable’ in USB settings. 

**When creating a Windows Samba (SMB) share on Slice, it keeps asking for a username and password** 

The details required are the User account and optional password used to log into Windows. If there is no password, create one. If that does not work, create a new User account and password and use that for the share. If there is still an issue, work through the section Transferring media and networking guide#How to setup Slice access to folders on a Windows computer. 
