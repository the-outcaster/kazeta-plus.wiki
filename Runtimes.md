These are updated runtime files from the [original runtimes](https://github.com/kazetaos/kazeta/wiki/Runtimes). They have upgraded versions of the UMU Launcher, Steam runtime, and GE-Proton. This page will also contain runtimes that aren't currently available with vanilla Kazeta.

These runtimes should be backward-compatible with vanilla Kazeta.

## Linux/Windows
- [Linux 1.1](https://github.com/the-outcaster/kazeta-plus/releases/download/runtimes/linux-1.1.kzr)
  - UMU-Launcher [1.3.0](https://github.com/Open-Wine-Components/umu-launcher/releases/tag/1.3.0)
  - Steam runtime sniper [3.0.20260218.209091](https://gitlab.steamos.cloud/steamrt/steamrt/-/wikis/Sniper-release-notes#steam-linux-runtime-30-sniper-depot-3020260218209091-steampipe-build-id--22023831)
- [Windows 1.1](https://github.com/the-outcaster/kazeta-plus/releases/download/runtimes/windows-1.1.kzr)
  - UMU-Launcher [1.3.0](https://github.com/Open-Wine-Components/umu-launcher/releases/tag/1.3.0)
  - Steam runtime sniper [3.0.20260218.209091](https://gitlab.steamos.cloud/steamrt/steamrt/-/wikis/Sniper-release-notes#steam-linux-runtime-30-sniper-depot-3020260218209091-steampipe-build-id--22023831)
  - [GE-Proton10-32](https://github.com/GloriousEggroll/proton-ge-custom/releases/tag/GE-Proton10-32)
- [Windows 1.2 (Experimental)](https://github.com/the-outcaster/kazeta-plus/releases/download/runtimes/windows-1.2-experimental.kzr)
  - UMU-Launcher [1.3.0](https://github.com/Open-Wine-Components/umu-launcher/releases/tag/1.3.0)
  - Steam runtime sniper [3.0.20260218.209091](https://gitlab.steamos.cloud/steamrt/steamrt/-/wikis/Sniper-release-notes#steam-linux-runtime-30-sniper-depot-3020260218209091-steampipe-build-id--22023831)
  - [GE-Proton10-32](https://github.com/GloriousEggroll/proton-ge-custom/releases/tag/GE-Proton10-32)
  - includes .NET 6.0.36 desktop runtime (needed for Link's Awakening DX HD to work)
  - `PROTONVERB` is now set to `waitforexitandrun` as opposed to `runinprefix`. This should help some Windows games that don't run with Windows 1.0/1.1, such as *BioShock Remastered* and *Sonic Adventure 2*
  - note that this is an experimental release and should only be used for games that need the aforementioned .NET desktop runtime or the `waitforexitandrun` Proton verb

## Emulators
- [Dolphin 1.0](https://github.com/the-outcaster/kazeta-plus/releases/download/runtimes/dolphin-1.0.kzr)
  - RetroArch [1.21.0](https://github.com/libretro/RetroArch/releases/tag/v1.21.0)
  - Dolphin 1.2.0
- [Dreamcast 1.0](https://github.com/the-outcaster/kazeta-plus/releases/download/runtimes/dreamcast-1.0.kzr)
  - RetroArch [1.22.2](https://github.com/libretro/RetroArch/releases/tag/v1.22.2)
  - Flycast 1.0

## Unofficial Runtimes
These haven't been tested by me and have been provided courtesy of Discord user **Loratadine Niacin**. Use at your own risk.

- [PC Engine 1.0](https://github.com/the-outcaster/kazeta-plus/releases/download/runtimes/pcengine-1.0.zip)
- [PlayStation 1 1.01](https://github.com/the-outcaster/kazeta-plus/releases/download/runtimes/playstation-1.01.zip)
- [Sega Saturn 1.0](https://github.com/the-outcaster/kazeta-plus/releases/download/runtimes/saturn-1.0.zip)
- [Sega CD 1.0](https://github.com/the-outcaster/kazeta-plus/releases/download/runtimes/segacd-1.0.zip)

## Changelog
- Added third-party runtimes:
  - PC Engine
  - PlayStation 1
  - Sega Saturn
  - Sega CD

- **11/12/2025:** updated all emulator runtimes to include GPLv2 license.

- **11/14/2025:** updated Linux and Windows runtimes with Steam runtime [3.0.20251110.180943](https://gitlab.steamos.cloud/steamrt/steamrt/-/wikis/Sniper-release-notes#steam-linux-runtime-30-sniper-depot-3020251110180943-steampipe-build-id-20785795).

- **11/22/2025:** added experimental Windows 1.2 runtime file that includes the .NET 6 desktop runtime (needed for Link's Awakening HD DX). Note that `PROTON_VERB` now defaults to `waitforexitandrun` as opposed to `runinprefix`. See the [UMU-Launcher FAQ](https://github.com/Open-Wine-Components/umu-launcher/wiki/Frequently-asked-questions-(FAQ)) for more details.

- **2/28/2026:**
  - added Dreamcast runtime (Flycast)
  - updated Linux and Windows runtimes:
    - UMU-Launcher 1.2.9 to [1.3.0](https://github.com/Open-Wine-Components/umu-launcher/releases/tag/1.3.0)
    - Steam runtime sniper 3.0.20251110.180943 to [3.0.20260218.209091](https://gitlab.steamos.cloud/steamrt/steamrt/-/wikis/Sniper-release-notes#steam-linux-runtime-30-sniper-depot-3020260218209091-steampipe-build-id--22023831)
    - GE-Proton 10-25 to [10-32](https://github.com/GloriousEggroll/proton-ge-custom/releases/tag/GE-Proton10-32)
    - compressed using LZMA as opposed to LZ4HC, to save disk space (this may be at the expense of increased loading times, however)

## Runtime Downloader
As of Kazeta+ 1.41, users can download runtimes through the BIOS in the Extras menu. This will save runtimes in `/usr/share/kazeta/runtimes/` on the internal drive.

Saving runtime files to the internal drive as opposed to the external media has a three-fold benefit:
1. Much faster Linux/Windows game loading times on CD/DVD. Load times aren't significantly faster on SD cards.
2. Save space on your optical disc/removable media.
3. You can make use of updated runtimes when you're using optical media, as opposed to being stuck with the runtime on the ISO that you burned onto the disc.

Once you've downloaded a runtime, you don't have to put it on your external media; all you have to do is just put your games(s) and the associated `.kzi` files with them.

Loading runtime priority is as follows:
1. `/usr/share/kazeta/runtimes/`
2. If the runtime isn't there, Kazeta+ will fall back to the runtime on the external media, if it's there.
3. If the runtime doesn't exist in either location, Kazeta+ will use `/usr/share/kazeta/runtimes/none.kzr`

## Making Your Own
Kazeta runtime files (`.kzr`) are compressed Enhanced Read-Only File System (EROFS) images. By default the file extension for these images are `.erofs`, but in Kazeta/Kazeta+'s case, they are renamed to `.kzr`. These images can be mounted to your system, from which you can copy over the existing files to a new directory and update the files as necessary before packaging it back up. 

You'll need to install `erofs-utils` on your system before you can mount or pack `.erofs` images. Check the [official documentation](https://erofs.docs.kernel.org/en/latest/install.html) for instructions on your specific distribution. Once that is installed, you can mount a `.kzr` runtime file with:

```
mkdir ~/mnt
sudo mount -o loop foo.kzr ~/mnt
```

A mounted Windows/Linux `.kzr` image will have a file/folder structure that will look something like this:

```
.kazeta/
  share/
    umu/
      steamrt3/
    run
    umu-run
.local/
  share/
    umu/ (link to .kazeta/share/umu/)
```

On the other hand, an emulator image might have a structure like this:

```
.config/
  retroarch/
    cores/
      <name-of-a-specific-core>.so
    (a bunch of other folders and config files)/
.kazeta/
  share/
    licenses/
    run
RetroArch.AppImage
```

Copy the mounted files over to a new place on your system, such as `~/Desktop/foo-kzr-raw-contents/`. You can then unmount the image with `sudo umount ~/mnt`.

Upgrade or change components as necessary. Modifying the Windows or Linux runtimes generally doesn't involve changing the `run` shell script in `.kazeta/share/`; you can just upgrade GE-Proton, UMU, and/or the Steam runtime and package the runtime back up. However, if you're making an emulator runtime file, you'll need to modify the execution path in the `run` script to point to whatever core you're working with. Cores can be downloaded directly from RetroArch. As an example, here's the `run` script for the Dolphin runtime:

```
#! /bin/bash

bash -c "./RetroArch.AppImage --libretro .config/retroarch/cores/dolphin_libretro.so $(cat $1)"
```

The script above launches the RetroArch AppImage and specifies the core file to load.

When finished, you can package up the new folder as a `.kzr` runtime file with:

`mkfs.erofs -zlz4hc <name-of-your-runtime-file>.kzr <folder-you-wish-to-pack>/`

An example of creating a Dolphin runtime file would look something like this:

`mkfs.erofs -zlz4hc dolphin-1.0.kzr dolphin-1.0-kzr-raw-contents/`

See the [EROFS documentation](https://erofs.docs.kernel.org/en/latest/mkfs.html) for more building and mounting options.

Once the `.kzr` has been packed, simply copy it over to your removable media, and point the cart's `.kzi` file to the new runtime file. An example of *Soul Calibur II* might look something like this:

```
Name=Soul Calibur II
Id=soul-calibur-ii
Exec=soul_calibur_ii/soul_calibur_ii.rvz
Icon=soul_calibur_ii/icon.png
Runtime=dolphin
```