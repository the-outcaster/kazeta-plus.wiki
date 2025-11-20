Kazeta+ comes with a custom InputPlumber profile that reverses the D-pad direction -- this is useful for native Linux titles that have the D-pad swapped. 

To use the profile, append the following to your `.kzi` file:

```
PreExec=busctl call org.shadowblip.InputPlumber /org/shadowblip/InputPlumber/CompositeDevice0 org.shadowblip.Input.CompositeDevice LoadProfilePath "s" /usr/share/inputplumber/profiles/dpad-fix.yaml
PostExec=busctl call org.shadowblip.InputPlumber /org/shadowblip/InputPlumber/CompositeDevice0 org.shadowblip.Input.CompositeDevice LoadProfilePath "s" /usr/share/inputplumber/profiles/default.yaml
```

If you're using a Steam Deck and you want the brightness control via the back paddles, replace the `.yaml` file names with `steam-deck-dpad-fix.yaml` in `PreExec` and `steam-deck.yaml` in `PostExec`.

Please note **this will only apply to the first connected gamepad.** If you want to apply it to another gamepad connected to your device, you will need to change `CompositeDevice0` to `CompositeDevice1`, etc.

It may be useful to add a sleep timer for a few seconds in the event a game loads too quickly without applying the D-pad fix, i.e. `PreExec=sleep 5 && busctl call org.shadowblip.InputPlumber /org/shadowblip/InputPlumber/CompositeDevice0 org.shadowblip.Input.CompositeDevice LoadProfilePath "s" /usr/share/inputplumber/profiles/dpad-fix.yaml`. This might happen in some cases where you load the cart immediately upon turning the console on and the fix isn't applied, but it works when launching the game in the BIOS.

To easily apply this fix to your cartridges, you can use the [KZI Cartridge Generator](https://github.com/the-outcaster/kzi-cartridge-generator) app.