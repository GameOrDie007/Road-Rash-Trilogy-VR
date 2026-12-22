# Road Rash Trilogy VR

![Road Rash Trilogy VR](docs/images/header.jpg)

Full decompilations of all three Sega Genesis games, Road Rash, Road Rash II and Road Rash 3: each game's code decompiled from its cartridge and rebuilt in C, then brought into VR
by Game Or Die. Ride from the seat or from behind the bike, swing at the other riders, lean to steer, and pick your
race from a biker bar. It plays flat on a monitor too.

## What you need

- A Windows 10 or 11 PC and a PC VR headset (SteamVR, Virtual Desktop or any OpenXR runtime). No headset: it plays flat.
- Your own cartridge files of the three games (USA/Europe versions). None are included:
  - Road Rash (USA, Europe)
  - Road Rash II (USA, Europe) (v1.2)
  - Road Rash 3 (USA, Europe)

## Install

**The easy way (Windows):** download **[Road Rash Trilogy VR Installer.exe](https://github.com/GameOrDie007/Game-Or-Die-Installer/releases/latest/download/Road.Rash.Trilogy.VR.Installer.exe)**, double-click it and press **INSTALL**.
On Linux? [Get the Linux beta](https://github.com/GameOrDie007/Game-Or-Die-Installer/releases/tag/linux).

Or by hand: download `Road-Rash-Trilogy-VR-1.0-PCVR.zip`, unzip it, and double-click `Setup.bat`. Setup installs
the game for you (no administrator), finds your cartridge files on the Desktop, in Documents and in Downloads, makes
a desktop shortcut and, if you want, a Steam library entry that SteamVR lists. A cartridge it does not find can be
dropped on the game's window at any time.

VR starts by itself when a headset is on. Each game's manual is in the Game Tome, in your hand.

Your saves and settings are in `Documents\Game Or Die\Road Rash`. To remove the game, run `Uninstall.bat` in its
folder (your saves stay). To send us logs, run `Collect logs.bat`: it puts one zip on your desktop.

## For tools and hubs

`Setup.bat -Quiet -Json [-Detect | -Uninstall | -Collect] [-NoShortcuts] [-AddToSteam | -NoSteam] [-CloseSteam]
[-Install <folder>] [-RomPath "<folder>;<folder>"]`. Exit codes: 0 done, 1 no cartridge found, 2 error. The
installed version is in `version.txt` in the game's folder.

## Support

Mods are always free. If you'd like to support more ports: https://patreon.com/GameOrDie

## Licence

Free to play; all rights reserved by Game Or Die (see LICENSE). Road Rash and its names belong to their owners.
Other people's parts keep their own licences, listed in the download's licenses folder.
