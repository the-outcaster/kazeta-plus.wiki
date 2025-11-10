## What You Should Know About CD/DVD Support
- it's experimental
- you may have on or off success launching a disc when turning the console on; sometimes it will try to run the disc, other times it will load the BIOS (likely this is a timing issue)
- loading times are painfully slow and take an average of about two minutes to load the game. An investigation is under way as to why this is happening [here](https://github.com/kazetaos/kazeta/issues/4); it may due to the disc copying the runtime `.kzr` file onto the internal drive first before trying to run the game
- multi-cart discs haven't been tested

## Making a Disc-Based Cart

The first thing you want to do, is test your cartridge on a SD card or USB flash drive and make sure it runs on Kazeta+. The last thing you want to happen, is to waste a disc because of a bad cartridge.

### Make the Game Folder
Copy your game into a folder anywhere on your system. In this example we will be walking through making a [SM64-Plus](https://github.com/MorsGames/sm64plus) cart.

Your folder structure might look something like this:

```
sm64-plus-dvd-attempt/
  sm64plus/
    sm64.us (the executable file)
    (other files and folders)
  sm64-plus.kzi
```
And your `.kzi` file would look like any other `.kzi` file you would typically make on a SD card or USB flash drive:

```
Name=SM64 Plus
Id=sm64-plus
Exec=sm64plus/sm64.us
Icon=sm64plus/icon.png
Runtime=none
```
### Making the ISO
Install `genisoimage` on your system. Installing this package will vary depending on your distribution and package manager. Make an ISO out of your game folder with:

`genisoimage -o <name-of-your-iso>.iso -J -R <the-folder-you-want-to-make-an-iso-out-of>/`

For example:

`genisoimage -o sm64plus.iso -J -R sm64-plus-dvd-attempt/`

The `-J` and `-R` flags tell `genisoimage` to use the Joliet and Rock Ridge extensions respectfully; otherwise the files inside of the ISO will have shortened names. Note that when you specify the directory with `genisoimage`, this folder will be *omitted* when the ISO is created. As such, the above example would look like this inside of the ISO:

```
sm64plus/
  sm64.us (the executable file)
  (other files and folders)
sm64-plus.kzi
```
You can then use a tool like Ark to preview the ISO and verify that the file and folder structure looks the way you want it to.

### Burn the ISO and Test
Once everything looks good, you can use a ISO burner of your choice to burn the ISO onto a blank CD/DVD. An example would be [Brasero](https://wiki.gnome.org/Apps/Brasero/).

Connect your disc drive to your Kazeta+ console, put the disc into the disc drive, and hopefully the game should run!