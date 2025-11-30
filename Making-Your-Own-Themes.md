A tool exists to make your theme creation life easier: the [KZI Cartridge Generator](https://github.com/the-outcaster/kzi-cartridge-generator).

Essentially, a theme is stored in `~/.local/share/kazeta-plus/themes/` and has the following structure:
```
<name-of-theme>/
  theme_sfx/
    back.wav
    move.wav
    reject.wav
    select.wav
  background.png (or .mp4)
  logo.png
  bgm.ogg
  font.ttf
  theme.toml
```

The `theme.toml` configuration file defines the following:
- the author of the theme
- the description of the theme
- the position of the main menu:
  - Center
  - TopLeft
  - TopRight
  - BottomLeft
  - BottomRight
- the font color:
  - white
  - black
  - pink
  - red
  - orange
  - yellow
  - green
  - blue
  - purple
- the cursor color (same colors as font)
- background scroll speed:
  - off
  - slow
  - normal
  - fast
- color gradient shift speed for the background (same choices as background scroll speed)
- cursor style: BOX or TEXT
- cursor blink speed: the cursor animation fading in/out
- cursor transition speed: how slow or how fast the cursor moves when navigating between options in the BIOS
- the background music track, as an .OGG or .WAV file
- the logo, as a PNG
- the background, as a PNG or MP4
- the font, as a TTF
- the sound effect pack folder, which contains a series of `.wav` files

As an example, the `theme.toml` file for the PS2 theme is as follows:
```
author = "Linux Gaming Central"
description = ""
menu_position = "Center"
font_color = "WHITE"
cursor_color = "BLUE"
cursor_style = "TEXT"
cursor_blink_speed = "OFF"
cursor_transition_speed = "OFF"
background_scroll_speed = "OFF"
color_shift_speed = "OFF"
bgm_track = "None"
logo_selection = "None"
background_selection = "ps2_background.png"
font_selection = "ps2_font.ttf"
sfx_pack = "ps2_sfx"

```

Some notes when making your own theme:
- just about every field is optional
- I recommend to *not* ship a logo, as it can get cluttered by various elements in the BIOS UI
- I recommend using a low-res background, to make it look more pixelated and retro-y
- BGM can either be a `.ogg` or `.wav` file, but I recommend using OGG to reduce the file size
- logo needs to be PNG. No other file types are supported. The Kazeta+ Theme Creator will try to convert the image as necessary if it's not PNG
- background can be either PNG if you want a static background image, or an MP4 if you want a motion-picture background
- font needs to be TrueType (TTF). OTF is not supported. You can use an app like [FontForge](https://fontforge.org/en-US/) to convert font files
- using your own sound effects for the BIOS needs to be in `.wav` format and put in a folder in your theme structure:
  - `back.wav` -- when going to a previous menu
  - `move.wav` -- when moving from one option to another
  - `reject.wav` -- when pressing the A button on gray text, when selecting the left or right arrow buttons in the DATA menu when there's only a single screen for saves, or when trying to delete a theme/runtime that doesn't exist
  - `select.wav` -- when entering a menu or switching between pages
- a useful resource to get sound effects is [The Sounds Resource](https://sounds.spriters-resource.com/)

From there, you can switch to your new theme in the Settings menu.

If you'd like to add your theme to the Kazeta+ theme repo, submit a [pull request](https://github.com/the-outcaster/kazeta-plus-themes/pulls).