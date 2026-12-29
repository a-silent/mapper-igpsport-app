# Mapper for iGPSPORT

[![Website](https://img.shields.io/badge/Website-mapper--igpsport.asilent.dev-2563eb)](https://mapper-igpsport.asilent.dev)
[![Videos on YouTube](https://img.shields.io/badge/YouTube-videos-ff0000?logo=youtube&logoColor=white)](https://www.youtube.com/playlist?list=PLD8aJQeQK4bw)

![Mapper for iGPSPORT: puts maps on iGPSPORT bike computers and keeps them up to date](docs/media/social-preview.png)

An app for Mac, Windows and Linux that puts maps on iGPSPORT bike computers and
keeps them up to date.

Website: <https://mapper-igpsport.asilent.dev>

**Maps not showing on your iGPSPORT after you copied them from a Mac?** It
is a known problem: maps copied to a BSC500, a BSC300 or another iGPSPORT
device from a Mac often do not work, and the device does not show them.
iGPSPORT itself warns that map files downloaded on a Mac or on Linux may be
corrupted, and tells people to use a Windows PC. Mapper writes the files in a
way the device reads correctly, so a Mac or a Linux PC is enough.

It is an unofficial tool: not made, endorsed or supported by iGPSPORT.

## Download

Version 0.19.0 · [what is new](https://github.com/a-silent/mapper-igpsport-app/releases/tag/v0.19.0) · [all versions](https://github.com/a-silent/mapper-igpsport-app/releases)

| System | File | Needs |
| --- | --- | --- |
| **Mac** | [Mapper-for-iGPSPORT-0.19.0-macOS.dmg](https://github.com/a-silent/mapper-igpsport-app/releases/download/v0.19.0/Mapper-for-iGPSPORT-0.19.0-macOS.dmg) | macOS 14 or newer, Apple Silicon and Intel |
| **Windows** | [Mapper-for-iGPSPORT-0.19.0-Windows-Setup.exe](https://github.com/a-silent/mapper-igpsport-app/releases/download/v0.19.0/Mapper-for-iGPSPORT-0.19.0-Windows-Setup.exe) | Windows 10 and 11, 64-bit |
| **Linux** | [Mapper-for-iGPSPORT-Linux-x86_64.AppImage](https://github.com/a-silent/mapper-igpsport-app/releases/download/v0.19.0/Mapper-for-iGPSPORT-Linux-x86_64.AppImage) | Ubuntu 22.04, Debian 12, Fedora 36 or newer; 64-bit Intel or AMD |
| **Linux, as a Flatpak** | [mapper-igpsport.flatpakref](https://github.com/a-silent/mapper-igpsport-app/releases/download/v0.19.0/mapper-igpsport.flatpakref) | a system with Flatpak: Fedora, Linux Mint, Pop!_OS, Steam Deck. On Ubuntu take the AppImage |

How to install it on each system is described [below](#install).

## Why

iGPSPORT publishes maps for its devices as archives you unpack and copy by
hand. On any computer it is hard to tell which version you have. Mapper does
the whole job for you.

## How it looks

![Connecting a device, choosing two maps and installing them](docs/media/demo.gif)

The recording uses a made-up device; the install in it is acted out.

## What it does

- Shows what is on the device: model, firmware, free space, and maps by
  country with their versions.
- Lists the maps the iGPSPORT website offers for your model.
- Tells you when a newer version of an installed map is available.
- Installs, updates and deletes maps, and checks every file it writes.
- Installs several maps in one go and tells you beforehand how long it will
  take.
- Keeps the previous version of a map when you update, so you can switch
  back, and asks after the update whether to remove it to make room.
- Cancel puts the device back the way it was.
- Updates itself: it tells you when a new version is out and installs it in
  one click.

## Devices

| Device | Maps |
| --- | --- |
| BiNavi Ultra | V4 |
| BSC500, BiNavi, BiNavi Air, iGS800 | V3 |
| iGS630S | V2 |
| BSC300, BSC300T, iGS630 | V1 |

"Maps" is the version of the maps iGPSPORT publishes for the model: models
with the same version get the very same map files. Check the first map you
install.

## Requirements

- One of:
  - a Mac with macOS 14 or newer, Apple Silicon or Intel;
  - a PC with Windows 10 or 11, 64-bit;
  - a PC with Linux, 64-bit Intel or AMD: Ubuntu 22.04, Debian 12, Fedora 36
    or another distribution of that age or newer.
- A USB cable that carries data, not only power.
- An internet connection to download maps.

## Install

Download the file for your system from the
[latest release](https://github.com/a-silent/mapper-igpsport-app/releases/latest).

### Mac

1. Open the downloaded `Mapper-for-iGPSPORT-…-macOS.dmg`.
2. Drag **Mapper for iGPSPORT** onto **Applications**.
3. Open it from Applications.

The app is signed and notarized by Apple, so it opens without warnings.

### Windows

1. Run the downloaded `Mapper-for-iGPSPORT-…-Windows-Setup.exe`.
2. Windows shows "Windows protected your PC", because the installer is not
   signed with a paid certificate. Press **More info**, then **Run anyway**.
3. Follow the installer. It installs for your user only and does not ask for
   an administrator.
4. Open **Mapper for iGPSPORT** from the Start menu.

To remove it, use **Settings → Apps → Installed apps** (on Windows 10:
**Settings → Apps → Apps & features**).

### Linux

There are two ways to have Mapper on Linux. It is the same program; they
differ in how it is installed and updated. If you are not sure which to
take, take the one file (AppImage): it runs on every system and updates
itself.

**As a Flatpak**, installed and updated by the system. This needs Flatpak in
the system: Fedora, Linux Mint, Pop!_OS and Steam Deck have it; Ubuntu does
not, unless you added it yourself. If the file below does not open, your
system has no Flatpak: take the one file instead, or add Flatpak first. How
to add it to each system is described at <https://flatpak.org/setup/>.

1. Download `mapper-igpsport.flatpakref` and open it. The software centre
   (Discover, GNOME Software) offers to install Mapper. In a terminal the
   same is
   `flatpak install https://mapper-igpsport.asilent.dev/mapper-igpsport.flatpakref`.
2. Open Mapper from the applications menu.

New versions come with the other updates of the system. To remove Mapper,
use the software centre. Inside the Flatpak Mapper does not keep the computer
awake during an install yet: do not let it sleep until the install is done.

**As one file** (AppImage), which updates itself:

1. Download `Mapper-for-iGPSPORT-Linux-x86_64.AppImage`. It is the whole
   program in one file; nothing is installed.
2. Allow it to run: in the file manager open the file's **Properties** and
   tick **Executable as Program** (the wording differs between desktops), or
   in a terminal run `chmod +x Mapper-for-iGPSPORT-*.AppImage`.
3. Open the file.

To remove it, delete the file. When a new version is out, Mapper tells you:
press **Update** and it downloads the new file, puts it in place of the old
one and starts it. Keep the file in a folder of your own, such as your home
folder: where Mapper may not change files, it cannot replace itself and opens
the download page instead.

The Linux version passes automatic checks on Ubuntu, Debian, Fedora, Arch and
openSUSE, including a full install onto a practice disk, and has been tried
with a real device, a BSC300.

## Use

[![Play the video: how to update the maps on an iGPSPORT bike computer with Mapper, 1 minute](docs/media/how-to.jpg)](https://youtu.be/svJByfapzco)

More videos: the [full 2-minute guide](https://youtu.be/oaRcPUbQd1Y) and the
[playlist on YouTube](https://www.youtube.com/playlist?list=PLD8aJQeQK4bw).

1. **Back up the device first.** Connect it, and copy everything on it to a
   folder on your computer. Mapper does not make a backup for you.
2. Open Mapper and connect the device with the cable. On a Mac, the first
   time macOS asks to let Mapper use a removable disk: allow it. On Linux, if
   the device does not show up in Mapper, open it once in your file manager.
3. Confirm the device model Mapper shows, or choose yours.
4. Press **Add maps** and tick the countries you want, or press **Update**
   on a map that has a newer version. Mapper shows what will change and how
   long it will take before it starts.
5. Wait for the install to finish. Writing to the device is slow: about a
   megabyte every three seconds, so a large country takes close to an hour.
   The computer stays awake until it is done.
6. Press **Safely eject** before you unplug the cable.

## Good to know

- Maps are downloaded from the iGPSPORT website and belong to their owners.
  Mapper does not contain or redistribute them.
- If an install fails, the map gets a red mark and the reason is shown under
  **Details**. Press **Retry**, switch to a kept version, or delete it.
- Older versions kept on the device take space. After an update Mapper asks
  whether to remove the version it has just put aside; any other you do not
  need goes with **Delete**.
- On a Mac, Mapper puts an empty file named `.metadata_never_index` in the
  top folder of the device when it is connected. It tells Spotlight, the
  search of macOS, not to build its index on the device. While that index is
  being written, an install is many times slower. The device does not use
  this file, and you can delete it.

## Report an issue

In the app, open **About → Report an issue**. It opens a report form
already filled in with your version, system and device model: describe what
happened and send it.

## Privacy

When something goes wrong, Mapper sends a short error report to its author,
so the problem can be found and fixed. This happens on its own, without
asking. It holds:

- what failed, the text of the error and where in the program it happened;
- the version of Mapper, your operating system, its version and the kind of
  processor;
- the model, hardware and firmware version of the connected device, and
  which kind of maps it uses;
- the name of the map that was being installed and the step it stopped at;
- the name and size of a map file on the device that could not be read;
- how the device is at that moment: whether it answers, how much room is
  free on it, and the names of the folders inside its `iGPSPORT` folder;
- the last steps Mapper noted about its own work: which maps it was
  installing, their sizes and how far each one got;
- which programs had the device open, when it could not be ejected.

Counts are sent on their own too, and they are not errors: they show how
Mapper is used and where it fails, so that it can be made better. Mapper
counts for its author:

- that it was opened; once a day, once a week and once a month that this
  copy is in use; once that it is new on this computer; that it is a newer
  version than the last time; with each of these, the language of your
  system and how long the copy has been in use (its first day, week or
  month, or longer);
- which device was connected: its model, hardware and firmware version,
  which kind of maps it uses, how many maps are on it, the size of its
  storage and how full it is, and the names of the folders inside its
  `iGPSPORT` folder (folders only, no files, and nothing from inside the
  folders of rides); that a device was not recognised or could not be read;
  that it was disconnected or plugged in again; on a Mac, that Spotlight
  was told to leave the device alone;
- that no device was found in 15 seconds of looking; and, when you
  pressed **Search again** and it did not help, how many removable disks
  your computer sees, how many of them have the file and the folder Mapper
  knows a device by, and how many could not be read. Numbers only: no
  names of disks, folders or files;
- that you opened the list of maps or the plan of an install, and whether
  you went on with it;
- that Mapper asked whether to remove the previous version of a map, and
  whether you removed it or kept it;
- that the install of a map was started, that it was finished, or that it
  was not and at which step, with the name and the size of the map and the
  room free on the device; how many files of the map were on the device
  already; that an install was cancelled or the device was disconnected
  during it;
- how fast maps were downloaded, how fast the device was written and read
  back, and how long an install took; that a device was written far
  slower than usual, with which programs had it open at that moment;
- that a map was deleted, and which one, or switched to another version,
  that the device was ejected or could not be and which programs had it
  open, that the map list could not be loaded, that you sent a full report;
- that Mapper offered you a new version of itself, and whether you
  installed it, skipped it or put it off; that Mapper could not update
  itself.

Each count and each report also holds the version of Mapper, your operating
system, the kind of processor and which Mapper it was (Mac, Windows, Linux
AppImage or Linux Flatpak). To count a copy once a day, Mapper keeps the
date of the last count and the day of its first start on your computer.
No number that tells one copy from another is made or sent.

The first time a device with maps of version V4 (BiNavi Ultra) is connected,
Mapper also sends, once, the names and sizes of the folders and files on it.
Rides and routes are only counted, never named, and map tiles are counted by
folder.

The window of an error also has the button **Send report and close**. Only
if you press it, a full report is sent. On top of the above it holds:

- Mapper's own install journal: which maps were installed and how it went,
  and the last things Mapper noted about its own work;
- the names and sizes of the folders and files on the device, its size and
  how much room is free on it. Rides and routes are only counted, never
  named;
- from the log the device keeps of itself, only the lines about its
  battery, its charging, its start and its switching off, and its firmware
  version. Nothing else of that log is sent: not the sensors, not the phone,
  not what the GPS said;
- on a Mac, how the device is connected (straight or through a hub, at what
  speed, and the product name of what is plugged in beside it), whether the
  screen is locked, and the times of the last six hours when a disk came or
  went, the screen was locked or went dark, and the Mac slept or woke. That
  is how the author can tell why a device left in the middle of an install.

When Mapper cannot find your device, its first page asks which model your
bike computer is and has the button **Send report**. That report holds the
model you chose, the same numbers of removable disks as above, the version
of Mapper and of your system, and nothing else. It is sent only when you
press the button.

No report holds your name, the name of your computer, your user folder,
the name you gave to the disk of the device, its serial number, or what is
inside any file of yours (but for the lines of the device's own log named
above). Mapper does not put your network address into a
report. Sentry, like any service on the internet, sees the address a report
comes from; it tells the country and the city from it and does not keep
the address. That is how the author sees in which countries and cities
Mapper is used.

Reports are received and stored by [Sentry](https://sentry.io), an error
reporting service, on servers in the United States. Nothing else is
collected: no advertising, no tracking.

## Terms

Free to use. The source code is not published. No warranty: you use Mapper
at your own risk. The full terms and the licenses of the software Mapper is
built on are in the app under **About → Licenses**.

"iGPSPORT" and the device names are trademarks of their owner and are used
only to say which devices the app works with.

© 2026 Andrii Tykhyi
