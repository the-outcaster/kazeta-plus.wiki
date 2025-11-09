These are updated runtime files from the [original runtimes](https://github.com/kazetaos/kazeta/wiki/Runtimes). These versions have upgraded versions of the UMU Launcher, Steam runtime, and GE-Proton. This page will also contain runtimes that aren't currently available with vanilla Kazeta.

Backwards compatibility with vanilla Kazeta hasn't been tested, but these runtimes should likely still work.

- [Linux 1.1](https://github.com/the-outcaster/kazeta-plus/releases/download/runtimes/linux-1.1.kzr)
  - UMU-Launcher [1.2.9](https://github.com/Open-Wine-Components/umu-launcher/releases/tag/1.2.9)
  - Steam runtime sniper [3.0.20250929.168600](https://repo.steampowered.com/steamrt3/images/3.0.20250929.168600/)
- [Windows 1.1](https://github.com/the-outcaster/kazeta-plus/releases/download/runtimes/windows-1.1.kzr)
  - UMU-Launcher [1.2.9](https://github.com/Open-Wine-Components/umu-launcher/releases/tag/1.2.9)
  - Steam runtime sniper [3.0.20250929.168600](https://repo.steampowered.com/steamrt3/images/3.0.20250929.168600/)
  - [GE-Proton10-25](https://github.com/GloriousEggroll/proton-ge-custom/releases/tag/GE-Proton10-25)
- [Dolphin 1.0](https://github.com/the-outcaster/kazeta-plus/releases/download/runtimes/dolphin-1.0.kzr)
  - RetroArch [1.21.0](https://github.com/libretro/RetroArch/releases/tag/v1.21.0)
  - Dolphin 1.2.0

## Making Your Own
Kazeta runtime files (`.kzr`) are compressed Enhanced Read-Only File System (EROFS) images. By default the file extension for these images are `.erofs`, but in Kazeta/Kazeta+'s case, they are renamed to `.kzr`. These images can be mounted to your system, from which you can copy over the existing files to a new directory and update the files as necessary before packaging it back up. 

You'll need to install `erofs-utils` on your system before you can mount or pack `.erofs` images. Check the [official documentation](https://erofs.docs.kernel.org/en/latest/install.html) for instructions on your specific distribution. Once that is installed, you can mount a `.kzr` with:

```
mkdir ~/mnt
sudo mount -o loop foo.kzr ~/mnt
```

Copy the mounted files over to a new place on your system, such as `~/Desktop/dolphin-1.0-kzr-raw-contents`. You can then unmount the image with `sudo umount ~/mnt`.

Upgrade or change components as necessary. When finished, you can package up the new folder as a `.kzr` runtime file with:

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