As of Kazeta+ version 1.43, users can now compress their games into `.kzp` EROFS images. This saves a tiny bit of space (about 10-15%, depending on the game and what engine it's using), and simplifies the process of sending files to and from your computer. Compressing games, at least based on my testings so far, doesn't make much of a difference as far as loading times are concerned.

Creating and mounting `.kzp` files can be done the easy way with [KZI Cartridge Generator](https://github.com/the-outcaster/kzi-cartridge-generator).

## The Process
Creating a `.kzp` file is similar to how [you'd make a runtime file](https://github.com/the-outcaster/kazeta-plus/wiki/Runtimes#making-your-own). You'll need `erofs-utils` -- installation instructions can be found on the [official website](https://erofs.docs.kernel.org/en/latest/install.html).

Put your game files and `.kzi` file inside of a folder. Do **NOT** include the runtime inside the folder. An example might look like this:
```
- dudelings_kzp/
  - dudelings/ 
    - (the game files)
  - dudelings.kzi
```

There are a few [compression techniques](https://erofs.docs.kernel.org/en/latest/mkfs.html#id3) that you can use. Some methods will result in a larger file size with faster compression times; others will take up less space at the expense of longer compression times. I generally go with `lz4` or `lz4hc`. To compress your game folder, you'd run something like this:

`mkfs.erofs -z<compression-method> <name-of-kzp>.kzp <name-of-folder-to-pack>`

For example, to compress *Dudelings* with `lz4hc`:

`mkfs.erofs -zlz4hc Dudelings.kzp dudelings_kzp/`

After the game folder has been compressed, simply copy the `.kzp` file over to your removable media and run it. Be sure to include the runtime separately, either on the internal drive, or along with the SD card/USB drive.

## Comparison of Compression Algorithms
Here are the file sizes of various games using different compression techniques, with the default compression level.

### Dudelings (Godot)
- uncompressed: 239 MB
- `lz4`: 214.3 MB
- `lz4hc`: 210.2 MB
- `lzma` -- **best compression**: 199.2 MB
-  `deflate`: 202.2 MB
- `libdeflate`: 202.1 MB
- `zstd`: 202.1 MB

### Sonic Adventure 2
- uncompressed: 3.1 GB
- `lz4`: 2.7 GB
- `lz4hc`: 2.6 GB
- `lzma`: 2.5 GB
- `deflate`: 2.5 GB
- `libdeflate`: 2.5 GB
- `zstd`: 2.6 GB

### Boomerang Fu (Unity)
- uncompressed: 664.9 MB
- `lz4`: 214.9 MB
- `lz4hc`: 193.1 MB
- `lzma`: 140.6 MB
- `deflate`: 193.3 MB
- `libdeflate`: 170.4 MB
- `zstd`: 187.2 MB

## Loading Times
### SD Card
I've compared loading times with *Sonic Adventure 2* with the Windows 1.2 runtime stored on the SD card (compressed with `lz4hc`):
- uncompressed: ~21 seconds
- `lz4`: ~53 seconds
- `lz4hc`: ~20 seconds
- `lzma`: ~21 seconds
- `deflate`: ~35 seconds
- `libdeflate`: ~20 seconds
- `zstd`: ~20 seconds

Conversely, loading SA2 as a `lzma` image with different Windows 1.2 runtime compression algorithms:
- uncompressed: ~28 seconds
- `lz4`: ~22 seconds
- `lz4hc`: ~19.5 seconds
- `lzma`: ~30 seconds
- `deflate`: ~21 seconds
- `libdeflate`: ~20 seconds
- `zstd`: ~21 seconds

Running the same tests as above, except the runtime is stored on the internal drive as opposed to the SD card:
- uncompressed: ~15 seconds
- `lz4`: ~17.5 seconds
- `lz4hc`: ~20 seconds
- `lzma`: ~27 seconds
- `deflate`: ~20 seconds
- `libdeflate`: ~21 seconds
- `zstd`: ~20.5 seconds

It's clear an uncompressed runtime stored on the internal drive results in the fastest load times. As such, here are the results of testing SA2 with different compression algorithms:
- raw game data (uncompressed): ~24 seconds
- uncompressed EROFS: ~14.5 seconds
- `lz4`: ~24 seconds
- `lz4hc`: ~24.5 seconds
- `lzma`: ~57 seconds
- `deflate`: ~24.5 seconds
- `libdeflate`: ~37 seconds
- `zstd`: ~25 seconds

### CD/DVD
I tested a multi-cart *Boomerang Fu* disc with multiple compression algorithms stored on it. The following are the results of the loading times, using an uncompressed Windows 1.1 runtime file stored on the internal drive:
- uncompressed: ~1 minute and 10 seconds
- `lz4`: ~50 seconds
- `lz4hc`: ~49 seconds
- `lzma`: ~44 seconds
- `deflate`: ~49 seconds
- `libdeflate`: ~54 seconds
- `zstd`: ~52 seconds

## Notes
- the `lzma` compression algorithm will save the most space, but it is also the most time-consuming to create
  - this method will look for *every* nook and cranny in the files to save space, but will take a long, *long* time to compress (due to `dedupe` [only supporting a single core](https://github.com/erofs/erofs-utils/issues/25) at the moment): `mkfs.erofs -zlzma,109 -C1048576 -Eztailpacking,fragments,dedupe <name-of-your-kzp>.kzp <folder-to-pack>`
  - it may be best to use `deflate`, `libdeflate`, or `zstd` if you want a good balance between space savings and not having to wait as long for `lzma` to compress
- `zstd` is a newer algorithm and may not be supported on distros with older versions of `erofs-utils`
- I haven't noticed a significant difference in file sizes when using level 1 compression vs. level 12; it may be best to just leave this at the default level (9)
- some games will *barely* save any space after they're compressed. For example, most Unreal Engine games already use compressed `.PAK` files for the game data. Compressing these games would be effectively useless if you were looking to save space
- on the other hand, other games (particularly with the Unity engine) will save *a lot* of space after they're compressed, such as Boomerang Fu, listed above
- if you're compressing a large game (say, 10+ GB), I recommend only using a single processor when compressing, to avoid your computer's RAM from being eaten up
  - to do so, add `taskset -c 0` before compressing, i.e. `taskset -c 0 mkfs.erofs -z<compression-method> <name-of-kzp>.kzp <name-of-folder-to-pack>`
  - this method takes longer, but at least your computer's resources won't be clogged up