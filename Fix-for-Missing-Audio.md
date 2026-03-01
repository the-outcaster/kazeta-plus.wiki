Some users may not have audio output after upgrading to Kazeta+. In this case, log into the console with `CTRL+ALT+F2` and open the `frzr` configuration file with a text editor:

`sudo nano /efi//loader/entries/frzr.conf`

Append `snd-intel-dspcfg.dsp_drivers=1` to the end of the "options" line. It should look like this:
```                                                                                                                                            
title kazeta-2025-0_545b900
linux /vmlinuz-linux


initrd /initramfs-linux.img
options root=LABEL=frzr_root rw rootflags=subvol=deployments/kazeta-2025-0_545b900 quiet splash loglevel=3 rd.systemd.show_status=auto rd.udev.log_priority=3 snd-intel-dspcfg.dsp_drivers=1
```

Save the file with `CTRL+O`, then restart the console.