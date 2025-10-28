Kazeta+ comes with a custom InputPlumber profile that reverses the D-pad direction -- this is useful for native Linux titles that have the D-pad swapped. 

To use the profile, append the following to your `.kzi` file:

```
PreExec=busctl call org.shadowblip.InputPlumber /org/shadowblip/InputPlumber/CompositeDevice0 org.shadowblip.Input.CompositeDevice LoadProfilePath "s" /usr/share/inputplumber/profiles/dpad-fix.yaml
PostExec=busctl call org.shadowblip.InputPlumber /org/shadowblip/InputPlumber/CompositeDevice0 org.shadowblip.Input.CompositeDevice LoadProfilePath "s" /usr/share/inputplumber/profiles/default.yaml
```

If you're using a Steam Deck and you want the brightness control via the back paddles, replace the `.yaml` file names with `steam-deck-dpad-fix.yaml` in `PreExec` and `steam-deck.yaml` in `PostExec`.

To easily apply this fix to your cartridges, you can use the new [1.6 update](https://github.com/the-outcaster/kzi-cartridge-generator/releases/tag/1.6) of the KZI Cartridge Generator app.