Kazeta and Kazeta+ make use of [InputPlumber](https://inputplumber.readthedocs.io/en/latest/) for gamepad input. Per the documentation:
> InputPlumber is an open source input routing and control daemon for Linux. It can be used to combine any number of input devices (like gamepads, mice, and keyboards) and translate their input to a variety of virtual device formats.

Sometimes, the default controller configuration that Kazeta/Kazeta+ ships with is not suitable depending on the game you're playing. For example, visual novels might require use of a keyboard, and will not work with a controller. Other games -- such as native Linux games -- may have the D-Pad input reversed. A custom InputPlumber profile can be used as a workaround in these cases.

As of Kazeta+ version 1.44, the user can now supply their own InputPlumber profiles on a per-game basis. Simply put the `.yaml` profile on your removable media, and point the `Controller=` field in your `.kzi` file to the profile.

As an example, if you're running a game where the D-pad input is reversed, you could have a `dpad-reversal.yaml` profile like this:

```
version: 1
kind: DeviceProfile
name: D-pad reversal
description: Reverses the D-pad input. Useful for Kazeta for native Linux games.
mapping:
  - name: up to down
    source_event:
      gamepad:
        button: DPadUp
    target_events:
      - gamepad:
          button: DPadDown
  - name: down to up
    source_event:
      gamepad:
        button: DPadDown
    target_events:
      - gamepad:
          button: DPadUp
  - name: left to right
    source_event:
      gamepad:
        button: DPadLeft
    target_events:
      - gamepad:
          button: DPadRight
  - name: right to left
    source_event:
      gamepad:
        button: DPadRight
    target_events:
      - gamepad:
          button: DPadLeft
```

To load this profile, you would specify your `.kzi` to something as follows:

```
Name=Dudelings
Id=dudelings
Exec=dudelings/dudelings_linux_build.x86_64
Icon=dudelings/icon.png
Runtime=linux-1.1
Controller=dpad-reversal.yaml
```

You can consult the [InputPlumber documentation](https://inputplumber.readthedocs.io/en/latest/usage/) for creating your own controller profiles by hand, or use [InputPlumber GUI](https://github.com/the-outcaster/inputplumber-gui) if you'd like a more user-friendly experience.