Users who are interested in using Kazeta+ will need to upgrade their existing Kazeta installation. No ISOs are planning on being shipped at this time.

1. Download the upgrade kit from the [Releases](https://github.com/the-outcaster/kazeta-plus/releases) section. Unzip the archive to a removable media, such as a USB flash drive or a SD card. If you don't have Ethernet and need to use Wi-Fi to upgrade, you'll also need to download and extract the [Kazeta Wi-Fi pack](https://github.com/the-outcaster/kazeta-plus/releases/download/v1.21.KAZETA%2B/kazeta-wifi-pack.zip) to the inside of the upgrade kit folder. So your upgrade kit might look something like this:

```
$ ls kazeta-plus-upgrade-kit-1.21
kazeta-wifi-pack  rootfs  upgrade-to-plus.sh
```

2. When you're ready to upgrade, insert the removable media into your Kazeta console as well as a keyboard. Open up a terminal while you're in the BIOS with `CTRL+ALT+F3` and log in with a username and password of `gamer`.

3. Unlock the filesystem with `sudo frzr-unlock`. I recommend also changing the default `gamer` password at this time with `passwd`.

4. Since we can't run the upgrade kit script directly from the removable media, we'll need to copy it over to the drive where Kazeta is installed. The following command will copy it to `/home/gamer/`:

`cp -r /run/media/<name-of-your-removable-media-label>/kazeta-plus-upgrade-kit-<version> ~`

5. To start the upgrade process, run (assuming you're in the `~` directory):

`sudo kazeta-plus-upgrade-kit-<version>/./upgrade-to-plus.sh`

The script is fully automated if you're using Ethernet (although you may have to run `sudo ethernet-connect` if you run into any issues). It will install all the necessary packages needed for Kazeta+ to work properly. If you're using Wi-Fi, you will be prompted to type in the SSID you want to connect to as well as the password for it. The upgrade process shouldn't take any longer than a minute or two.

When it's done, simply reboot. If you see the Kazeta+ splash screen, you've upgraded successfully!