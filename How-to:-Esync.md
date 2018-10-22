# What is Esync?

Esync removes wineserver overhead for synchronization objects. This can increase performance for some games, especially ones that rely heavily on the CPU. [A more detailed explanation can be found here](https://github.com/zfigura/wine/blob/esync/README.esync).

## How to use Esync with Lutris

* **systemd:**<br> 
On distros **using** systemd (**Arch**, **Ubuntu**, **Mint** and [others](https://en.wikipedia.org/wiki/Systemd#Adoption)), you (with root privileges or `sudo`) need to edit both `/etc/systemd/system.conf` and `/etc/systemd/user.conf` by adding `DefaultLimitNOFILE=1048576`. If `DefaultLimitNOFILE=` already exist in both `system.conf` and `user.conf`, add `1048576` after `=` and make sure to uncomment the line (remove the `#`) to make it functional.<br><br>
Once the files are edited, reboot for the changes to take effect. To verify if the limits were applied, run `ulimit -Hn` to see open files limit (it should report `1048576`).<br><br>
On Ubuntu 18.04 (and above) this is set in the same manner as described in **Non-systemd systems** below
***
* **Non-systemd:**<br> 
On distros **not using** systemd (Void, Alpine, and [others](http://without-systemd.org/wiki/index.php/Linux_distributions_without_systemd)) you (with root privileges or `sudo`) need to edit `/etc/security/limits.conf`.<br>
Change `username` to your actual username. Once the file is edited, reboot for the changes to take effect, and verify by running `ulimit -Hn` to see the new limit (`1048576`).

>      username soft nofile 1048576
>      username hard nofile 1048576

![https://i.imgur.com/Yv2Lnvy.png](https://i.imgur.com/Yv2Lnvy.png)

Use our `esync` wine versions (it's recommended to use latest versions):

![https://i.imgur.com/84n8OB8.png](https://i.imgur.com/84n8OB8.png)

Add `WINEESYNC` as an environment variable under your game's System options and set it to the value of `1` to enable it.

![https://i.imgur.com/nRZwhrd.png](https://i.imgur.com/nRZwhrd.png)

## Why doesn't Lutris provide Esync installers?

Esync requires the user to increase system-wide limits (likely beyond their distro's preset value) with root privileges, which Lutris cannot do for you. However, Lutris can provide Wine packages that are built with Esync patches, and game installers that enable it.