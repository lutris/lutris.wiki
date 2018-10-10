# What is Esync?

Esync removes wineserver overhead for synchronization objects. This can help some games, that are CPU bound, run faster. [Learn more information here.](https://github.com/zfigura/wine/blob/esync/README.esync)

## How to use Esync with Lutris

* **Systemd systems:**<br> 
On distributions using systemd (**Arch**, **Ubuntu**, **Linux Mint** and many other popular distributions), you need to edit both `/etc/systemd/system.conf` and `/etc/systemd/user.conf` by adding `DefaultLimitNOFILE=1048576` (requires root privileges, or `sudo`). If `DefaultLimitNOFILE=` already exist in both system.conf and user.conf file, add `104857` after `=` and make sure to uncomment the line to make it functional.<br>
Reboot for the changes to take affect. To check if they got applied, run `ulimit -Hn` to see open files limit. It should return the number you set previosly. <br>
On Ubuntu 18.04 (and above) this is set in the same manner as described in **Non-systemd systems** below
***
* **Non-systemd systems:**<br> 
Edit `/etc/security/limits.conf` with your text editor of choice. Editing this file is necessary to avoid running into problems. <br>
Important:** Must be run with `sudo`. Change `username` to your actual username. Restart your session for the change to take effect.

>      username soft nofile 1048576
>      username hard nofile 1048576

![https://i.imgur.com/Yv2Lnvy.png](https://i.imgur.com/Yv2Lnvy.png)

Use our esync wine versions.

![https://i.imgur.com/84n8OB8.png](https://i.imgur.com/84n8OB8.png)

Add `WINEESYNC` as an environment variable under your game's System options and set it to `1` to enable.

![https://i.imgur.com/nRZwhrd.png](https://i.imgur.com/nRZwhrd.png)

## Why doesn't Lutris provide Esync installers?

Esync requires the user to edit a file with root privileges, as a consequence, Lutris cannot do this for you. Lutris can, however, provide "Esync ready" Wine versions and installers but that's at most what it can do.

Most of the Blizzard Games now enable it by default, assuming the users have heard enough about esync to increase their limits. Performance gains are significant in Blizzard Games.