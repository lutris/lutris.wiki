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

## Config.wtf Tweaks
The following tweaks should be set in Config.wtf by hand. Some of them can be set with ```/console Option <value>```

### worldPreloadNonCritical 0
This reduces loading times when switching zones. Source: [Blue Post](https://us.battle.net/forums/en/wow/topic/20749718759?page=151#post-3014)

### gxTextureCacheSize
This CVar controls how much of your graphics card's onboard memory is allocated to textures in-game. Source: [GamePedia](https://wow.gamepedia.com/CVar_gxTextureCacheSize) and [Forum Post](https://us.battle.net/forums/en/wow/topic/3229374095). You have to figure out what works best for your videocard. You can test this the best in Suramar atm, when turning the camera it can become choppy. Start with 1/2 your video RAM, go up and down from there.