# Blizzard App
Blizzard App is the game launcher for Blizzard. It works with DX11, and expects you to use Windows 7 or higher, or it will start complaining that your operating system is too old.

## Dependencies for Blizzard App

### Wine dependencies
Wine dependencies are **REQUIRED** for proper functionality of Battle.Net and games.
<br>_**NOTE: While Lutris does provide its own Wine, it doesn't provide the dependencies for it by default.<BR>You NEED TO install them manually.**_

* To get Wine dependencies on **Arch** and Arch-based distributions (**Antergos**, **Manjaro**), install `wine-staging`:
<br>`sudo pacman -S wine-staging`<br>
* To get Wine dependencies on **any other distribution** (including **Ubuntu**, **Linux Mint**), install Wine Staging by follwing instructions [at WineHQ](https://wiki.winehq.org/Download).
### DXVK dependencies
If you are using a DXVK or DXVK version of the installer, please get vulkan-loader dependencies as described in [How to: DXVK](https://github.com/lutris/lutris/wiki/How-to:-DXVK). <br> They are **_required_** to make Battle.Net work.

### System dependencies for fixing font rendering errors:
This is needed for Blizzard App social chat. And also to stop a spinning Blizzard icon
* Arch: ttf-ms-fonts (AUR)
* Ubuntu / Debian: ttf-mscorefonts-installer
* Solus: sudo eopkg bi --ignore-safety https://raw.githubusercontent.com/solus-project/3rd-party/master/desktop/font/mscorefonts/pspec.xml (You must enter "Yes" when asked.) / sudo eopkg it mscorefonts*.eopkg;sudo rm mscorefonts*.eopkg
* Fedora / OpenSuse: First, you need to install some dependencies : curl cabextract xorg-x11-font-utils fontconfig / And now : rpm -i https://downloads.sourceforge.net/project/mscorefonts2/rpms/msttcore-fonts-installer-2.6-1.noarch.rpm
* Gentoo: corefonts

### System dependencies required for Battle.net online access:
* Arch: lib32-gnutls lib32-libldap lib32-libgpg-error
* Ubuntu: libgnutls30:i386 libldap-2.4-2:i386 libgpg-error0:i386
* Solus: libgnutls libgnutls-devel libgnutls-32bit libgnutls-32bit-devel openldap-devel openldap-32bit-devel libgpg-error-devel libgpg-error-32bit libgpg-error-32bit-devel
* OpenSuse: libgnutls.so.30 libgnutls-devel libgnutls.so.28 libldap libgpg-error (Or libgpg-error.so.0)
* Fedora: gnutls gnutls-devel openldap openldap-devel libgpg-error (Both i686 and x86_64 versions)
* Gentoo: gnutls libgpg-error

## Other dependencies
These dependencies you usually get from other software you install, but it could still be missing on a fresh install:
* Ubuntu / Debian: libsqlite3-0:i386
* Fedora: sqlite2.i686 sqlite2.x86_64 
* Gentoo: sqlite
* Arch Linux: lib32-sqlite (Need the multilib repo activated in /etc/pacman.conf)
* Solus: sqlite3 sqlite3-32bit
* Other distros: Something like that (your debug will complain)

## Issues with Blizzard App
Even though Blizzard App works perfectly for installing and launching games when you have the above dependencies installed. There are some things to note.

### A required DLL could not be found
If using OpenGL: Make sure you have 32 bit drivers installed (Blizzard App is 32 bit)

If using DXVK, and it works with OpenGL: Make sure you install Vulkan correctly, including 32 bit.

### Spinning Icon, no login buttons
Go to options for Blizzard App - disable hardware acceleration.

You might also have success if you try [deleting the app's cache directory](https://us.battle.net/support/en/article/34721), which will be in the wine prefix's `drive_c/ProgramData/` directory.

### Black screen when starting game
Go to options for Blizzard App - disable streaming

### Sleeping Agent / issues with installing / updating :
<details>
<summary>Click to view screenshots</summary>
<br>

Greyed out install button:

![](https://cdn.discordapp.com/attachments/288951868082749441/482531076712169472/unknown.png)

Blizzard Agent went to sleep:

![](https://i.imgur.com/ZJnpWRD.png)

</details>
<br>

There are 4 things you can try:
1. Close Blizzard App, press the "Stop" square button stop all process in the prefix, wait 5 seconds, try again. 
2. The same as 1, but also closing Lutris and reopening it.
3. (Greyed out install button) Go to winetricks and install windows-dll "ie8" and "vcrun2015" (don't forget to change the windows version back to the one you want in wine configuration if needed)
4. Close Blizzard App fully and wait a bit until all its processes exit. But just in case, terminate Battle.Net, Agent.exe and wineserver with: 

`killall Agent.exe Battle.net.exe wineserver` 

Then, inside the prefix Blizzard App is installed in, find `drive_c/ProgramData` folder and delete both `Battle.net` and `Blizzard Entertainment`. Open Blizzard App again and wait a little bit, the error should disappear.

To restore your existing game installations  after this, simply open Settings>Game Install/Update and click "Scan for Games".

### It simply won't start
Try to change executable from `Battle.net Launcher.exe` to `Battle.net.exe`, and try again.

### Blizzard Error: The Application Encountered an unexpected error
This can be caused by bad fonts (for example, `all-repository-fonts` from AUR). Try removing them.<br><br>
It can also be caused by missing 32-bit Vulkan loader. Refer to [How-To:-DXVK](https://github.com/lutris/lutris/wiki/How-to:-DXVK) for instructions.
### Various .exe errors
The following .exes will throw errors:
* SystemSurvey.exe
* Battle.net Helper.exe

You can just close the error. If you want to get rid of the errors, use winetricks and change a setting "nocrashdialog".

## Wine32
For the Battle.net Client to work, you need the 32-bit version of WINE because the client is 32-bit, even though the games it launches are 64-bit. But for this to work, you need to add the 32-bit architecture.
* Ubuntu, run this in your terminal: `dpkg --add-architecture i386`
* Other distros: look at your documentation

## Limit FPS ingame from Blizzard App
See: https://us.battle.net/support/en/article/32248

## 32-bit Nvidia
When you install the nvidia-driver package, it might not necessarily install the 32-bit libraries, which is a problem because Battle.net is a 32-bit app. Check your distro documentation for the correct packages.
