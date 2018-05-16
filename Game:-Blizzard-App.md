# Blizzard App
Blizzard App is the game launcher for Blizzard. It works with DX11, and expects you to use Windows 7 or higher, or it will start complaining that your operating system is too old.

## Dependencies for Blizzard App

### Wine dependencies that fix some errors:
Please ensure you have wine and all of its dependencies installed on your system:
[How to get out of Wine dependency hell](https://www.gloriouseggroll.tv/how-to-get-out-of-wine-dependency-hell/)

### System dependencies for fixing font rendering errors:
This is needed for Blizzard App social chat.
* Arch: ttf-ms-fonts
* Ubuntu / Debian: ttf-mscorefonts-installer wine32 wine64
* Solus: sudo eopkg bi --ignore-safety https://raw.githubusercontent.com/solus-project/3rd-party/master/desktop/font/mscorefonts/pspec.xml (You must enter "Yes" when asked.) / sudo eopkg it mscorefonts*.eopkg;sudo rm mscorefonts*.eopkg
* Fedora / OpenSuse: First, you need to install some dependencies : curl cabextract xorg-x11-font-utils fontconfig / And now : rpm -i https://downloads.sourceforge.net/project/mscorefonts2/rpms/msttcore-fonts-installer-2.6-1.noarch.rpm
* Gentoo: corefonts

### System dependencies required for Battle.net online access:
* Arch: lib32-gnutls lib32-libldap lib32-libgpg-error
* Ubuntu: libgnutls30:i386 libldap-2.4-2:i386 libgpg-error0:i386
* Solus: libgnutls libgnutls-devel libgnutls-32bit libgnutls-32bit-devel openldap-devel openldap-32bit-devel libgpg-error-devel libgpg-error-32bit libgpg-error-32bit-devel
* Fedora / OpenSuse: libgnutls.so.30 libgnutls-devel libgnutls.so.28 libldap libgpg-error (Or libgpg-error.so.0)
* Gentoo: gnutls libgpg-error

## Other dependencies
These dependencies you usually get from other software you install, but it could still be missing on a fresh install:
* Ubuntu / Debian: libsqlite3-0:i386
* Fedora: libsqlite (Or libsqlite.so.0)
* Gentoo: sqlite
* Arch Linux: lib32-sqlite (Need the multilib repo activated in /etc/pacman.conf)
* Other distros: Something like that (your debug will complain)

## Issues with Blizzard App
Even though Blizzard App works perfectly for installing and launching games when you have the above dependencies installed. There are some things to note.

### Various .exe errors
The following .exes will throw errors:
* SystemSurvey.exe
* Battle.net Helper.exe

You can just close the error. If you want to get rid of the errors, use winetricks and change a setting "nocrashdialog".

### Blizzard App is evil
Yes, well, only under Wine Staging 2.18 to 2.21 due to a bug. It doesn't shut down cleanly, and keeps trying to grab mouse input. That shows in Blizzard games with trouble turning your camera, or in Hearthstone by having trouble clicking cards. So for now the workaround is running the following in a terminal after you start a game:

`killall Battle.net.exe Agent.exe`

## Wine32
For the Battle.net Client to work, you need the 32-bit version of WINE because the client is 32-bit, even though the games it launches are 64-bit. But for this to work, you need to add the 32-bit architecture.To do that, run this in your terminal: `dpkg --add-architecture i386`
