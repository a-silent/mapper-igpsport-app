# Mapper for iGPSPORT

An app for Mac and Windows that puts maps on iGPSPORT bike computers and keeps
them up to date.

It is an unofficial tool: not made, endorsed or supported by iGPSPORT.

**[Download for Mac and Windows](https://github.com/a-silent/mapper-igpsport-app/releases/latest)** · macOS 14 or newer, Apple Silicon and Intel · Windows 10 and 11, 64-bit · [all versions](https://github.com/a-silent/mapper-igpsport-app/releases)

![Mapper for iGPSPORT: puts maps on iGPSPORT bike computers and keeps them up to date](docs/media/social-preview.png)

## Why

iGPSPORT publishes maps for its devices as archives you unpack and copy by
hand. On a Mac the copied maps often do not show up on the device, and on any
computer it is hard to tell which version you have. Mapper does the whole job
for you and writes the files in a way the device reads correctly.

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
  back.
- Cancel puts the device back the way it was.
- Updates itself: it tells you when a new version is out and installs it in
  one click.

## Devices

| Device | Status |
| --- | --- |
| BSC500 | Tested on a real device |
| BiNavi, BiNavi Air, iGS800 | Same maps as BSC500, not tested |
| iGS630S | Not tested |
| BSC300, BSC300T, iGS630 | Not tested |
| BiNavi Ultra, iGS620 | Not supported yet |

"Not tested" means Mapper knows the map format of the model, but nobody has
tried it on a real device yet. Check the first map you install.

## Requirements

- A Mac with macOS 14 or newer, Apple Silicon or Intel; or a PC with
  Windows 10 or 11, 64-bit.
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

To remove it, use **Settings → Apps → Installed apps**.

## Use

1. **Back up the device first.** Connect it, and copy everything on it to a
   folder on your computer. Mapper does not make a backup for you.
2. Open Mapper and connect the device with the cable. On a Mac, the first
   time macOS asks to let Mapper use a removable disk: allow it.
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
  **Details**. Install it again, switch to a kept version, or delete it.
- Older versions kept on the device take space. Delete the ones you do not
  need with **Delete**.

## Problems and feedback

In the app, open **About → Problems and feedback**. It opens a report form
already filled in with your version, system and device model: describe what
happened and send it.

## Terms

Free to use. The source code is not published. No warranty: you use Mapper
at your own risk. The full terms and the licenses of the software Mapper is
built on are in the app under **About → Licenses**.

"iGPSPORT" and the device names are trademarks of their owner and are used
only to say which devices the app works with.

© 2026 Andrii Tykhyi
