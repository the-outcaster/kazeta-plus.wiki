![Multi-cart](https://i.imgur.com/sMcHoTI.png)

To have a cart with multiple games, you'll need to have a `.kzi` file for each game. For example...
```
gamer@kazeta:/run/media/multi-cart$ ls
boomerang_fu      dudelings      ex-zodiac      Fraymakers      kazeta         logs        windows-1.0.kzr
boomerang_fu.kzi  dudelings.kzi  ex-zodiac.kzi  fraymakers.kzi  linux-1.0.kzr  lost+found
```

Both your `.kzr` runtime files and `.kzi` files will need to be on the root of the removable media. If you insert a multi-game cart in your console prior to turning it on, it will immediately boot into the *first* `.kzi` file that it finds. For example, in the case above, *Dudelings* would be the game that will run.