## Requirements
These are the current requirements to test the Kazeta+ BIOS as of version 1.43. The list of dependencies may get updated over time as new features get added.

Note that you may need to adjust the package names depending on what distro you're using for development -- the list below is for Fedora.
- `cargo`
- `openssl-devel`
- `dbus-devel`
- `alsa-lib-devel`
- `ffmpeg-free-devel`
- `clang`

## Development
```
git clone https://github.com/the-outcaster/kazeta-plus.git
cd kazeta-plus/bios/src
cargo run --release --features dev
```

## Notes
- I highly recommend using the `dev` flag -- as you can see above -- when testing the Kazeta+ BIOS binary on your dev PC, for the following reasons:
  - disables any `sudo` prompts in the terminal, since some functions are re-written to write to your local `~` directory as opposed to places like `/usr/share/kazeta/runtimes/`
  - you can test games installed on your SD card/USB drive/optical disc (it sort of acts like a game launcher)
  - a "d" is appended to the version number, to let you know you're actively in development
- when you are done developing and want to test the BIOS on a production console, you can run `cargo build --release`, which will disable the `dev` checks. The binary will be stored in `bios/target/release/`. You can use [OpenSSH](https://github.com/the-outcaster/kazeta-plus/wiki/Enabling-SSH-Access) to transfer the BIOS over to your console, i.e. `sudo cp kazeta-bios /usr/bin/ && sudo chown root:root /usr/bin/kazeta-bios && reboot`
- if you make modifications to any of the shell scripts in `rootfs/usr/bin/`, after you've copied them over to your production machine, make sure they have root permissions, i.e. `sudo chown root:root /usr/bin/<name-of-script>`
- you can test a debug version of the BIOS by simply passing `cargo run --features dev`. However, this significantly increases the BIOS binary size, and it takes much longer to load assets. The debug version of the BIOS will be stored in `bios/target/debug/`