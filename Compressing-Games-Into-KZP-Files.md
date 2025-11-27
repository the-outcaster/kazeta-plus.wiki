As of Kazeta+ version 1.43, users can now compress their games into `.kzp` EROFS images. This saves a tiny bit of space (about 10-15%, depending on the game and what engine it's using), and simplifies the process of sending files to and from your computer. It *may* also help with loading times, but I haven't tested this enough to confirm this.

Creating a `.kzp` file is similar to how [you'd make a runtime file](https://github.com/the-outcaster/kazeta-plus/wiki/Runtimes#making-your-own). You'll need `erofs-utils` -- installation instructions can be found on the [official website](https://erofs.docs.kernel.org/en/latest/install.html).

Put your game files and `.kzi` file inside of a folder. Do **NOT** include the runtime inside the folder. An example might look like this:
```
- dudelings_kzp/
  - dudelings/ 
    - (the game files)
  - dudelings.kzi
```

There are a few [compression techniques](https://erofs.docs.kernel.org/en/latest/mkfs.html#id3) that you can use. Some methods will result in a larger file size with better performance; others will take up less space at the expense of longer load times. I generally go with `lz4` or `lz4hc`. To compress your game folder, you'd run something like this:

`mkfs.erofs -z<compression-method> <name-of-kzp>.kzp <name-of-folder-to-pack>`

For example, to compress *Dudelings* with `lz4hc`:

`mkfs.erofs -zlz4hc Dudelings.kzp dudelings_kzp/`

After the game folder has been compressed, simply copy the `.kzp` file over to your removable media and run it. Be sure to include the runtime separately, either on the internal drive, or along with the SD card/USB drive.

## Notes
- some games will *barely* save any space after they're compressed. For example, most Unreal Engine games already use compressed `.PAK` files for the game data. Compressing these games would be effectively useless if you were looking to save space
- you may want to experiment with the compression technique to find the right trade-off between saved space and loading times
  - this method will look for *every* nook and cranny in the files to save space, but will take a long, *long* time to compress (due to `dedupe` [only supporting a single core](https://github.com/erofs/erofs-utils/issues/25) at the moment): `mkfs.erofs -zlzma,109 -C1048576 -Eztailpacking,fragments,dedupe <name-of-your-kzp>.kzp <folder-to-pack>`
- if you're compressing a large game (say, 10+ GB), I recommend only using a single processor when compressing, to avoid your computer's RAM from being eaten up
  - to do so, add `taskset -c 0` before compressing, i.e. `taskset -c 0 mkfs.erofs -z<compression-method> <name-of-kzp>.kzp <name-of-folder-to-pack>`
  - this method takes longer, but at least your computer's resources won't be clogged up