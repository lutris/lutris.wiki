# Wine
For running Windows games on Linux, you need [Wine](https://www.winehq.org/). Most of the time, you want to most recent wine-staging, this should be the "best" wine for your game. In specific cases you might need to run a older/patched version of wine(staging) for a game. These older/patched wine versions is exactly what Lutris can provide for you. Installer scripts for certain games can make sure you get that older/patched wine version for that specific game. You can manage these Wine versions installed in your system, by rightclicking "Wine" and select "Manage Versions"

## Wine dependencies
Wine is the base system to run Windows games. Some games require specific .dlls to be implemented in Wine. To get these .dlls on your system you have 2 choices:

1. Install Wine-Staging. See https://wiki.winehq.org/Download for your distribution.
2. Use the [Lutis-runtime](https://github.com/lutris/lutris/wiki/Lutris-Runtime). If you don't have Wine installed in your system, Lutris will default to using a "runtime". The Runtime is a Lutris wine + a collection of .dlls that are made available to your game. It is based on the "Steam" Runtime. Plenty of games will run with only this. However, if it doesn't, see (1).

### Installing on Ubuntu 18.04
Currently no repo exists for Ubuntu 18.04 so to workaround that do the following:

    sudo dpkg --add-architecture i386
    wget -nc https://dl.winehq.org/wine-builds/Release.key
    sudo apt-key add Release.key
    sudo add-apt-repository https://dl.winehq.org/wine-builds/ubuntu/
    sudo nano /etc/apt/sources.list

Replace `bionic` with `artful` in the `/etc/apt/sources.list` entry: 
`deb http://dl.winehq.org/wine-builds/ubuntu/ artful main`

    sudo apt update
    sudo apt install --install-recommends winehq-staging

### Extra dependencies
If your game still crashes. Enable logging output for the game. Wine will throw errors telling you what is still missing in your system (or Lutris runtime). Locate the appropriate package in your distrobution repositories and install it.