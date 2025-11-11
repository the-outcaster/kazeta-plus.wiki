As of Kazeta+ version 1.4, Steam comes pre-installed. Though using Steam breaks the simplistic design philosophy of Kazeta, there are some games that use Denuvo or other types of DRM, that simply will *refuse* to run without the Steam client. I added Steam as a workaround for this.

It might be useful to create a Steam library on your SD card and download your Steam games to this path, as opposed to having Steam download the games directly to Kazeta+'s internal drive. On your desktop, open Steam, go to Settings -> Storage -> Add Drive (from the dropdown menu), and add a new install path to your SD card. Now, when you try to install a new game, Steam will prompt you where you want to install it to.

![SD card path for Steam](https://i.imgur.com/oIQ9cRO.png)

To use Steam, make a cartridge with `Exec=steam`. An example might look like this:
```
Name=Steam
Id=steam
Exec=steam
Icon=icon.png
```
Having a keyboard and mouse on hand while using Steam for the first time on Kazeta+ is recommended. When launching the Steam cartridge, Steam will download whatever components it needs to run, then you'll be prompted to log in (using the QR code makes logging in significantly easier). Now, you can add the path to your SD card by going to Settings -> Storage -> Add Drive (from the dropdown menu). The path that you want to add is:

`/var/kazeta/run/cart/SteamLibrary/`

Now, you should be able to install and load games that are stored on your SD card.

Once you're comfortable with your settings, you might want to have Steam launch in Big Picture Mode by default on subsequent launches for easier gamepad navigation. Simply append `-tenfoot` to the `Exec=steam`, like so:
```
Name=Steam
Id=steam
Exec=steam -tenfoot
Icon=icon.png
```