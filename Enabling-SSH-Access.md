As of Kazeta+ version 1.4, `openssh` comes pre-installed. SSH allows you to remotely log in to your Kazeta+ console from another computer on your local network, making debugging sessions significantly easier (for example, viewing session logs in `/var/kazeta/`), while also allowing you to wirelessly transfer files to and from your console. Consult the [Arch Wiki](https://wiki.archlinux.org/title/OpenSSH) for more info.

Log into the Kazeta+ console with `CTRL + ALT + F3`. If you haven't done so already, *please* change the default `gamer` password -- for security purposes -- with `passwd`.

Open up the SSH config file with:

`sudo nano /etc/ssh/sshd_config`

Change `PasswordAuthentication` from `no` to `yes`:
```
AuthorizedKeysFile      .ssh/authorized_keys
PasswordAuthentication yes
ChallengeResponseAuthentication no
UsePAM yes
PrintMotd no # pam does that
Subsystem       sftp    /usr/lib/ssh/sftp-server
```
Save the configuration with `CTRL + O`, then exit nano with `CTRL + X`. Then reload the `sshd` daemon:

`sudo systemctl restart sshd`

Get the IP address of your console with `ip addr`. Now, on your remote computer, you can log in to your Kazeta+ console with:

`ssh gamer@<ip-address-of-your-console>`

Enter the password of your console, then you'll be logged in!