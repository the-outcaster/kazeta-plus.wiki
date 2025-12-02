## What You Should Know About CD/DVD Support
- it's experimental
- you may have on or off success launching a disc when turning the console on; sometimes it will try to run the disc, other times it will load the BIOS (likely this is a timing issue)
- loading times are painfully slow when using the Linux or Windows runtimes on the disc; they can take an average of about two minutes to load Linux games, and about seven minutes with Windows games. See the [issue tracker](https://github.com/kazetaos/kazeta/issues/4) on the vanilla Kazeta repo for more info
  - to compensate, you can place the Linux and Windows runtime files in `/usr/share/kazeta/runtimes/` on Kazeta+'s internal drive. This will significantly decrease loading times, while also saving space on your disc. You might do something like this to copy a runtime from your SD card to your internal SSD: `cp /run/media/<name-of-your-removable-media>/linux-1.1.kzr ~ && sudo mv ~/linux-1.1.kzr /usr/share/kazeta/runtimes/`
  - games that don't use a runtime, or use an emulator runtime, are fairly quick by themselves, so copying the runtime files over to the internal drive generally isn't necessary
- multi-cart discs work! See the [multi-cart page](https://github.com/the-outcaster/kazeta-plus/wiki/Multi%E2%80%90Cart-Logic) for more info on getting a multi-cart setup to work
- you can use [KZI Cartridge Generator](https://github.com/the-outcaster/kzi-cartridge-generator) to create and burn game and audio CDs/DVDs

## Making a Disc-Based Cart

### 1. Test the Cart on Other Media
The first thing you want to do, is test your cartridge on a SD card or USB flash drive and make sure it runs on Kazeta+. The last thing you want to happen, is to waste a disc because of a bad cartridge.

### 2. Make the Game Folder
Copy your game into a folder anywhere on your system. In this example we will be walking through making a [SM64-Plus](https://github.com/MorsGames/sm64plus) cart.

Your folder structure might look something like this:

```
sm64-plus-dvd-attempt/
  sm64plus/
    sm64.us (the executable file)
    (other files and folders)
  sm64-plus.kzi
  none.kzr
```
And your `.kzi` file would look like any other `.kzi` file you would typically make on a SD card or USB flash drive:

```
Name=SM64 Plus
Id=sm64-plus
Exec=sm64plus/sm64.us
Icon=sm64plus/icon.png
Runtime=none
```
### 3. Making the ISO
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
none.kzr
```
You can then use a tool like Ark to preview the ISO and verify that the file and folder structure looks the way you want it to.

### 4. Burn the ISO and Test
Once everything looks good, you can use a ISO burner of your choice to burn the ISO onto a blank CD/DVD. A few examples would be [Brasero](https://wiki.gnome.org/Apps/Brasero/) or [KZI Cartridge Generator](https://github.com/the-outcaster/kzi-cartridge-generator).

Connect your disc drive to your Kazeta+ console, put the disc into the disc drive, and hopefully the game should run!