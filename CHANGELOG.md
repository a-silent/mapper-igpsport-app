# Changelog

What changed in each version of Mapper for iGPSPORT. Newest first.
Changes that are not released yet go under a section named `Unreleased`.

## 0.21.0 — 2027-01-02

- A map with a very long name no longer hides the buttons of every map. A
  BiNavi Ultra comes with a pack of maps the website names with twelve
  countries, "Belize / Costa Rica / Cuba / …". The name stood in one line,
  wider than the window, and **Details** and **Delete** of all the maps
  were past the right edge. A long name now goes on several lines.
- The same name in the windows on the way of such a map. The plan of an
  install, the questions before a delete and before a switch of version, and
  the summary after an install of several maps were as wide as the name, up
  to wider than the screen. The window of an install or a delete in progress
  and the question about previous versions cut the name at their edge. In
  **Add maps** the name ended in "…". Now the name goes on several lines in
  all of them, and no window is as wide as its name.

## 0.20.0 — 2027-01-01

- BiNavi Ultra: Mapper no longer writes a list of its own for each map into
  `MapperArchive/installed` on the device. One written by an earlier
  version is removed when the map is next updated or deleted. It is still
  written for a map whose archive on the website brings no lists, so that
  an older neighbouring map does not replace its newer tiles, whatever the
  device's own lists say of that map.
- BiNavi Ultra: a map is deleted by what the iGPSPORT website holds for it:
  only files that an install brings back are removed, and files other maps
  on the device use stay. A list of the device about the map stays as well
  when the website's archive brings none of that name. The United States on
  a device from the factory can be deleted. Until Mapper has read from the
  website which files the maps on the device share, nothing is deleted, and
  Mapper says so.
- BiNavi Ultra: the maps on the device are now told by what the iGPSPORT
  website holds for each country. A map is on the device when its routing
  file is. It is up to date when its map and routing files are the
  website's, has an update when they differ, and is shown as incomplete
  when some are missing; **Update** makes it whole. The dates in the
  device's own lists no longer decide it.
- BiNavi Ultra: the United States are shown on a device that has them from
  the factory.
- BiNavi Ultra: what the website's archives hold is read several times
  faster, and is kept on the computer: an archive is read again only when
  the website has a new version of it.
- BiNavi Ultra: a map that was deleted came back in the list and could be
  deleted again and again. The device has a file of climbs from the factory
  for some countries (Germany, Poland, Portugal, the United Kingdom, the
  United States and others) that the iGPSPORT website does not give, and
  Mapper took that file alone for the map. It no longer does: a map that is
  shown this way now is gone from the list by itself.
- BiNavi Ultra: deleting or updating a map no longer removes its climbs when
  the website does not give them for that country. Mapper deletes only what
  can be installed again.
- BiNavi Ultra: an update no longer removes files of the version before that
  the new version does not name.
- BiNavi Ultra: the map of China could not be read from the website (its
  list of files came out empty). It can now.
- **Reload** asks the website again for what it could not read about a
  map's archive. Until now that was asked once: a map whose files are the
  website's went on saying **Update available**, and a BiNavi Ultra showed
  its maps as its own lists give them, until Mapper was started again.

## 0.19.0 — 2026-12-30

- BiNavi Ultra: deleting the map of the United States that came with the
  device left its three routing files behind, about 9 GB. The device keeps
  them under names of their own (`S1`, `S2`, `S3`) and does not say whose
  they are. Mapper now also asks the iGPSPORT website which routing and
  climbs files belong to a map, and removes them with it.
- A report sent with **Send report and close** now tells more of why a
  device left in the middle of an install: the lines of the device's own log
  about its battery and its switching on and off, and on a Mac how the
  device is connected and when disks came and went, the screen was locked
  or dark, and the Mac slept. The window says so above the button, and the
  README lists it under what a report holds.
- A report sent with **Send report and close** was lost when Mapper was
  closed right after: putting it together takes a few seconds. Mapper now
  waits for it before it leaves, up to 20 seconds.
- A device that switched itself off in the middle of the check after a long
  write ("writing to the device failed", with the map already written): one
  person lost three installs in a row this way. No device was seen to leave
  while a map is written to it, so during the check Mapper now writes to the
  device as an install does, a little about every second, into a file of its
  own that it removes at the end. The check takes about a tenth longer. If
  the device leaves all the same, the file is removed the next time the
  device is connected.
- The question about the previous versions kept after an update now names
  each of them: the map, its version and its size. Asked about several maps,
  it has a box by each one, all ticked at first: untick the ones to keep,
  and **Remove** removes the rest. Until now it said only "the previous
  versions of 3 maps".
- "Remove" pressed after the device had left the computer by itself (a
  window left open for hours) ended in "Could not remove the previous
  version", and the question never came again. Now Mapper asks the device
  for something first: if it is gone, Mapper says that nothing was removed
  and asks again when the device is connected. The same when the device
  leaves while the files are being removed.
- A button that cannot be pressed now looks so: a red-lettered button
  (Remove, Delete) that was switched off looked the same as a live one.

## 0.18.0 — 2026-12-28

- Mapper did not find a BiNavi Ultra at all: it looked for the file
  `Device.bin` at the top of the device, and a BiNavi Ultra has none
  there. Now a disk that has the iGPSPORT folder and no such file is
  searched for it for a moment, and if the file is nowhere, Mapper asks:
  it names the disk and its size and lets you choose the model, with
  BiNavi Ultra chosen already when the disk looks like one. **Not my
  device** leaves the disk alone until it is plugged in again. Nothing is
  written to such a disk before you answer. The firmware of a device
  found this way is shown as "not known".

## 0.17.0 — 2026-12-28

- After **Eject**, a device left on the cable comes back as a disk a few
  seconds later, and Mapper opened it under the window that still said
  "You can unplug the cable". That window now closes when the device is
  back.
- Mapper no longer ejects a device by itself after 3 minutes with nothing
  going on (new in 0.16.0). A device that stays on the cable comes back
  as a disk a few seconds after it is ejected, so Mapper ejected it
  again and again. A device is ejected only when you press **Eject**.

## 0.16.0 — 2026-12-28

- The About window is new: short, with links to the website of Mapper, to
  the videos on YouTube and to the project page on GitHub. "Problems and
  feedback" is now named "Report an issue". The long text about privacy
  and risk is one step away, under "Privacy and terms".
- After a search that did not help, the question "Which bike computer do
  you have?" lost its last word. It has a line of its own now.
- The first screen told you to turn the bike computer **on**, and the
  advice shown when no device is found said to turn it on again. That
  was wrong: the device shows up as a disk only when it is **off** and
  the cable is plugged in. Both texts now say to turn it off. This is
  the likely cause of some "Mapper cannot find the device" reports.
- Mapper did not start on Windows when `AppData\Local` already had a file
  named `mapper` where Mapper keeps its downloads (seen once). Now Mapper
  keeps them among the system's temporary files in that case.
- When the iGPSPORT website lists a map and does not give its download
  (seen on BSC300T), Mapper said "no connection to the iGPSPORT website"
  and installed none of the chosen maps. Now it names the map, says that
  it is not on the website now, and installs the other maps.
- The report "Mapper cannot find the device" now also says why a disk
  could not be read (the kind of the system's error and its number, no
  name of a disk), for each disk your computer sees and Mapper cannot
  open.
- A device that waited a long time for a large map to download could
  leave the computer before the map came, and the install failed with
  "the device has no iGPSPORT/Maps folder" (seen on a BSC500 after a
  download of 40 minutes). Mapper now gives the device a small write
  every half a minute while the map downloads, the way it already does
  while it checks the written files.
- A device left connected with nothing going on may disconnect by
  itself, which is not a safe way to go. After 3 minutes in which nothing
  happens in Mapper, it now asks "Eject the device?" and counts 30
  seconds: **Keep connected** stops the count, and with no answer Mapper
  ejects the device safely and says so. This is not done while maps are
  installed.
- If you were away when an install ended and never closed the window
  that says how it went (the device was ejected meanwhile, or the
  computer restarted), Mapper tells you the next time you connect the
  same device: which maps were installed and which were not, and it asks
  again about the previous versions kept on it. It tells only what is
  still so: a map removed or changed since, on this or another
  computer, is left out.
- On a Mac, a device connected for the first time could still be
  indexed by Spotlight a few minutes later, and a map was then written
  at a few kilobytes a second (seen once: 6 KB/s). Mapper marks the
  device as not to be indexed, and the mark works only from the next
  mount: now a device marked for the first time is always unmounted and
  mounted again at once, which takes about five seconds.
- "Remove previous version" pressed after the device had left removed
  nothing and said nothing. Now Mapper says that nothing was removed and
  asks again when the device is connected.

## 0.15.0 — 2026-12-18

- An install could stop with "content on the device differs from the
  archive" when the file on the device was right: the device had been read
  wrongly (seen once, on a file of 1.2 GB). Now Mapper reads such a file
  once more before it calls the map failed. You see it as the step
  "Checking a file once more".
- When no device is found in 15 seconds, the first page gets the button
  **Search again**; a thin bar shows how much of that time has passed. If
  pressing it does not help either, Mapper says what to check
  and asks which model your bike computer is: you choose it from a list
  and press **Send report**. The link "Device not showing up?" is gone:
  its advice is now on the page itself.
- **BiNavi** and **BiNavi Air** are now among the devices Mapper was tried
  on: a map was installed on each and checked against the site's archive.

## 0.14.0 — 2026-12-15

- A whole map could still be marked "Incomplete" when its file names a wrong
  size inside itself and Mapper did not install it. Now Mapper marks a file
  in two cases: it wrote the file itself and the file has changed since, or
  the iGPSPORT site gives a file of this name with another size.

## 0.13.0 — 2026-12-11

- A map was sometimes marked "Incomplete: … size differs from the header"
  when it was whole: a few files on the iGPSPORT site name a wrong size
  inside themselves (seen in Finland). A file that Mapper has checked against
  the site is no longer marked.
- Six more maps for the BSC300, BSC300T and iGS630 now install: Azerbaijan,
  Georgia, Benin, Morocco, Bermuda and ES3500 (a part of Spain).

## 0.12.0 — 2026-12-10

- **BiNavi Ultra**: its maps can now be installed, updated and deleted. They
  are of a new kind: a country is many small files, and neighbouring
  countries share some of them. Deleting a map leaves the files that other
  maps on the device use. The device holds one version of a map: an update
  takes the place of the current one. Before the first change Mapper asks
  you to back up the device.
- The largest maps (over 4 GB to download) could not be checked before an
  install. Now they can.
- Some older maps could not be downloaded: Albania, Croatia, Serbia, Norway
  and about ten more in the lists of BSC300, BSC300T, iGS630 and iGS630S.
  The site gives their addresses in a form its own server does not answer
  to; Mapper now puts them right. Most of them come as a single map file
  and not as an archive: Mapper installs these too.
- **Add maps**: a map the site gives another map's file for is marked
  "not available" and cannot be chosen. New Caledonia had the file of
  Andorra, and Mapper installed Andorra under its name.
- **Before you start** and **About**: the whole text now fits; its last line
  was cut off.

## 0.11.0 — 2026-12-08

- Windows: what is new in an update can be read with the dark theme of
  Windows too. It was black letters on a dark background.
- When the `Maps` or `Router` folder is missing on the device, Mapper makes
  it and goes on with the install. Before, the install stopped with "the
  device has no iGPSPORT/Router folder".
- A map the device came with is no longer marked with a red **!** as
  incomplete when it is whole. Its file is built a little differently from
  the ones on the site, and Mapper took that for damage.
- **Safely eject**: when the system does not let the device go, Mapper asks
  twice more over a few seconds before it tells you. What holds a device
  open often lets go by itself in a moment.
- **Cancel**, deleting a map and switching its version no longer wait for
  what other programs are writing. Mapper now makes sure only its own
  changes have reached the device; before, it asked the system to finish
  all writing to every disk, and that could take very long.
- The bar of used room on the device turns yellow when a large map of your
  model may no longer fit, and red when a usual one does not; a **!** sign
  appears under it. Click the bar, the sign or the line beside it to read
  what it means. The measure is the list of maps the
  site offers for the model, so it is megabytes on one device and gigabytes
  on another.
- After a map is updated and checked, Mapper asks whether to remove the
  previous version and says how much room it takes. Until now it was always
  kept, and devices filled up. **Keep** is the answer of Enter and of Esc.
- Mac: installs are no longer many times slower when Spotlight, the search
  of macOS, is indexing the device. A 60 MB map could take two hours instead
  of four minutes, and **Cancel** could wait half an hour. When a device is
  connected, Mapper now tells Spotlight to leave it alone: it puts an empty
  file named `.metadata_never_index` on the device and, if Spotlight is
  already at work, reconnects the device, which takes a few seconds.
- When the device does not answer at the start of an install, Mapper says
  so and tells you to plug it in again. It used to say that the device has
  no `iGPSPORT/Router` folder, also when the folder was there.

## 0.10.0 — 2026-12-06

- Linux: **Safely eject** works in the Flatpak and on newer systems with
  the AppImage. It failed there with "The system did not let the device
  go", and Mapper could not keep the computer awake during an install:
  the system's own programs were started with Mapper's libraries and did
  not start.

## 0.9.0 — 2026-12-06

- **Licenses** has the texts of the licenses of the libraries Mapper is
  built with that were still missing there.
- Texts: one word for one thing ("the iGPSPORT website", "Checking the
  written files", "Safely eject"), megabytes where bytes were shown, and a
  plain reason with what to do next where a raw system error was shown.
- Hints are readable in the dark look.
- Linux Flatpak: the windows no longer say that Mapper keeps the computer
  awake or checks for its own updates, which it does not do there.
- The notes of a new version in the update window are shown as plain text,
  without the marks used to write them.
- A report you send no longer carries, in the install journal, the name of
  the device's disk from an earlier run or the name of your home folder.
- The list of third-party software matches what Mapper is built with.
- Mac: **Safely eject** gives up after a minute and says what to do,
  where it could wait for the system without end.
- Mapper no longer stays on "Finding out the device model" when the
  connection breaks while the list of models is loading.
- Windows: a virus scanner still reading a downloaded map no longer makes
  Mapper call maps that were installed failed.
- A map whose download turns out damaged half-way through writing no longer
  leaves the device with half a map and no mark: the previous version is put
  back.
- Updating a map keeps the whole previous version. A file that was the
  same in both versions (the contours, as a rule) used to stay out of the
  kept version, so switching back gave a map without it, and **Cancel**
  during such an update could not put the previous version back.
- Kept versions of maps that have no date in their file names no longer take
  each other's place on the device.
- Deleting a version says so when the device did not let it be deleted.
- Mapper now counts for its author how it is used and where it fails: that
  it was opened or updated, which device model was connected and which
  folders its `iGPSPORT` folder has, that a map was
  installed or not, how fast the device was written, that it was ejected,
  and the like. With each count go the version of Mapper and the kind of
  system (Mac, Windows, Linux AppImage or Flatpak). Nothing that tells who
  you are or one copy from another. The notice at start-up, **About** and
  the README say what is counted.
- BSC300 is now a tested model: a map install was tried on a real one, on
  Linux. The mark "Not tested on this model" no longer shows for it.

## 0.8.0 — 2026-12-06

- Linux: Mapper can now be installed as a Flatpak. The system's software
  centre (Discover, GNOME Software) installs it from the file
  `mapper-igpsport.flatpakref` and then updates it together with the rest of
  the system. The single-file version (AppImage) stays and keeps updating
  itself. Inside the Flatpak Mapper does not keep the computer awake during
  an install yet: do not let it sleep until the install is done.
- Linux: **Eject** now also works on systems that have the disk service but
  not its command line tool: Mapper asks the service directly.

## 0.7.0 — 2026-12-05

- Linux: Mapper now updates itself. When a new version is out, the window
  that says so has the button **Update**: Mapper downloads the new file,
  checks its signature, puts it in place of the old one and starts it. If
  anything fails, the file you have stays as it was. Where Mapper may not
  change files, it says so and opens the download page.
- Linux: the file is now named `Mapper-for-iGPSPORT-Linux-x86_64.AppImage`,
  without the version, so that the name stays true after an update. The
  version is in the title of the window.
- Linux: the file starts when opened the usual way. Versions 0.5.0 and 0.6.0
  could stop at once with "Security validation failure"; the tool that
  packs the program was the cause, and its previous version is used again.
  The build now also starts the file the way people do.

## 0.6.0 — 2026-12-05

- While written files are read back and checked, Mapper now writes a small
  file of its own to the device every half a minute and removes it at the
  end. A BSC500 that was only read for several minutes disappeared from the
  computer in the middle of the check; the write is there to prevent that.
- The title of the window now shows the version, so a screenshot tells
  which one it is.
- Installing a map again is faster. Mapper first reads the files of that
  version already on the device and compares them with the download; the
  ones that are the same stay, and only the rest is written. After an
  install that was cut short during the check, nothing has to be written a
  second time.
- A map whose install failed now says "Install failed" and has the button
  **Retry**. Before, it was shown as "Update available", as if a new
  version were out.
- A report sent after the device has disappeared now still tells its model
  and firmware, and the full report holds the list of files as it was the
  last time the device was read. Before, such a report had neither.

## 0.5.0 — 2026-12-05

- Mapper now sends a short anonymous error report to its author when
  something goes wrong: what failed, the version, your system and the device
  model. Nothing that tells who you are, and nothing of what is inside your
  files.
- The window of an error has a new button, **Send report and close**. It
  sends a full report: also the install journal and the names and sizes of
  the folders and files on the device. The window says what the report holds.
  What exactly is sent is also listed under **Privacy** in the README.
- A device that cannot be read, or an error Mapper did not expect, is now
  explained in a window. Before, Mapper just kept waiting or did nothing.
- Fixed: switching a map to another version again, after a switch that was
  cut short (the cable pulled out), could delete a part of that map from the
  device.
- If writing a map fails half-way (the device is full, or it stops
  answering and comes back), the version that was active is put back.
  Before, the map was left without an active version.
- Map files whose names end in capital letters (`.MAP`, `.RTD`) are now seen
  on a Mac and on Linux too.
- Fixed: no map could be installed on a BSC300 or BSC300T. Mapper stopped
  with "The device has no iGPSPORT/Router folder", although the maps of these
  devices come without routing data and need no such folder.

## 0.4.0 — 2026-12-03

- Mapper for Linux: one AppImage file for 64-bit Intel and AMD computers,
  nothing to install. It runs on Ubuntu 22.04, Debian 12, Fedora 36 and other
  distributions of that age or newer. When a new version is out, it tells you
  and opens the download page.
- The Linux version has passed automatic checks, including a full install onto
  a practice disk, but has not been tried with a real device yet.

## 0.3.0 — 2026-12-02

- Mapper for Windows 10 and 11, with an installer. It updates itself the same
  way as on a Mac. The installer is not signed with a paid certificate, so
  Windows asks before it runs: press **More info**, then **Run anyway**.
- The files you download now carry the version in their names.
- Fixed: **Check for Updates…** was missing from the application menu on a Mac.
- Fixed: a map could be offered an update forever. The website sometimes
  gives a map a later date although its files are the same; such a map is
  now shown with the website's date and as up to date.

## 0.2.0 — 2026-12-02

- Install several maps in one go: tick them in **Add maps** and they are
  installed one after another. To update several maps at once, tick the ones
  marked "older".
- You see how long it will take before you start, for each map and in total,
  and how much time is left while it runs. The forecast gets better as Mapper
  learns how fast your device is.
- While one map is being written, the next one is already downloading.
- If one map fails, the others are still installed, and a summary at the end
  shows what happened to each.
- Cancel undoes only the map being written; maps already installed stay.
- The Mac stays awake until the install is done, so a long install is not cut
  off by sleep.
- Messages ("installed", "ejected", errors) are the app's own windows now,
  in the same look as the rest of it, with the country's flag.
- The screen shown while no device is connected now tells you what to do,
  shows that Mapper is looking for the device, and has advice for when the
  device does not show up.
- Cancel and Esc now ask "Stop the install?" first, so a long install is not
  lost to one stray key.
- A download that fails because of the network is tried again by itself
  before the map is given up.
- You are told when an install stopped because the device was disconnected.
- Errors say what happened in plain words, for example that the connection
  was lost or that the disk of the computer is full.
- The forecast in **Add maps** now matches the one in the install plan.
- Fixed: an unusual error during an install could leave the progress window
  open forever.
- Fixed: the install plan could keep waiting forever after an odd reply from
  the website or when the device was unplugged.
- Archives left behind by an install that was cut short are removed the next
  time Mapper starts.
- Mapper opens at once. The start-up notice, the check for a new version and
  the search for the device now come one after another, each on screen, and
  the device model is asked before the maps are shown.
- Reading a connected device takes a moment instead of many seconds.
- While a connected device is got ready, one line says what is being done:
  reading device info, checking map and routing files, finding out the model,
  getting the map list. The maps appear once, complete, with their names.
- The map list loads faster after the first run.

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
