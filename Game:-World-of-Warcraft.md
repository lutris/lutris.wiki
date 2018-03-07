# World of Warcraft
World of Warcraft works fine under Linux. There was a bottleneck with Wine that is being addressed by [Wine-PBA](https://github.com/acomminos/wine-pba). Since DX9 is broken and will not be fixed by Blizzard anymore, you have to use World of Warcraft with DX11 now.

## Blizzard App
World of Warcraft is installed and updated by Blizzard App. It is advised to install World of Warcraft game data outside of the Wine Prefix, so that when you want to make a fresh install of the prefix, you can just delete and recreate without losing the game data.

### **IMPORTANT:** Dependencies need to be installed first
The installer for WoW actually installs Blizzard app. Make sure you have the dependencies listed on the page there installed: [Blizzard App](https://github.com/lutris/lutris/wiki/Game:-Blizzard-App). If you do not do this, you will not be able to install World of Warcraft.

### Additional command line options
You can set these in game options in the Blizzard App:
* To always use DX11, use: -d3d11
* To always use DX9, use: -d3d9