# Changelog

What changed in each version of Mapper for iGPSPORT. Newest first.
Changes that are not released yet go under a section named `Unreleased`.

## 0.1.0 — 2026-12-02

First version. For macOS 14 or newer, on both Apple Silicon and Intel Macs.

### What it does

- Shows the connected iGPSPORT bike computer: model, firmware, free space,
  and the maps on it grouped by country, with their versions.
- Lists the maps the iGPSPORT website offers for your model and tells you
  when a newer version of an installed map is available.
- Installs and updates maps straight from the website, showing what will
  change before anything is written.
- Writes maps in a way the device reads correctly. Maps copied to the device
  in Finder on a Mac often do not show up; maps installed by Mapper do.
- Checks every written file against the downloaded one and marks the map if
  the check fails.
- Keeps the previous version of a map on the device when you update, lets
  you switch back to it, and lets you delete versions one by one.
- Cancel at any moment puts the device back the way it was.
- Detects the device model and asks you to confirm it; you can choose it by
  hand if it is not recognised.
- Light and dark themes.
- Updates itself: it tells you when a new version is out, shows what changed
  and installs it in one click. You can also check from the application menu.
- "Problems and feedback" in About opens a report form already filled in with
  your version, system and device model.

### Devices

- Tested on a real device: BSC500.
- Offered but not tested on a real device: BiNavi, BiNavi Air, iGS800,
  iGS630S, BSC300, BSC300T, iGS630.
- Not supported yet: BiNavi Ultra, iGS620.

### Known limitations

- macOS only.
- Mapper does not back up the device. Copy its contents to your computer
  before you start.
- A few maps for the older models are published in a form Mapper cannot
  install yet.
