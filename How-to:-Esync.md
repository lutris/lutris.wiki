# What is Esync?

Esync removes wineserver overhead for synchronization objects. This can help some games, that are CPU bound, run faster. [To learn more about Esync follow this link.](https://github.com/zfigura/wine/blob/esync/README.esync)

## How to use Esync with Lutris

**Note:** On distributions using systemd, the settings in `/etc/security/limits.conf`
will be overridden by systemd's own settings. If you run `ulimit -Hn` and it
returns a lower number than the one you've previously set, then you can set `DefaultLimitNOFILE=1048576`

***

Edit `/etc/security/limits.conf` with your text editor of choice. Editing this file is necessary to avoid running into problems. 

***Important:** Must be run with `sudo`. Change `username` to your actual username. Restart your session for the change to take effect.

    username soft nofile 204800
    username hard nofile 204800

![https://i.imgur.com/iISH4Nl.png](https://i.imgur.com/iISH4Nl.png)

Use our esync wine versions.

![https://i.imgur.com/84n8OB8.png](https://i.imgur.com/84n8OB8.png)

Add `WINEESYNC` as an environment variable under your game's System options.

![https://i.imgur.com/nRZwhrd.png](https://i.imgur.com/nRZwhrd.png)

## Why doesn't Lutris provide Esync installers?

Esync requires the user to edit a file with root privileges, as a consequence, Lutris cannot do this for you. Lutris can, however, provide "Esync ready" Wine versions and installers but that's at most what it can do.