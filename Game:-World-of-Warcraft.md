# World of Warcraft
World of Warcraft works great in Linux. DX9 / OpenGL renderer for WoW are gone, you need to use DX11. DX11 to OpenGL in Wine(Staging) is slow, but if you use DXVK you will get great fps. If for some reason you cannot use DXVK, use a build that has Wine-PBA in it, see [Performance / PBA](https://github.com/lutris/lutris/wiki/Performance-Tweaks).

## Blizzard App
World of Warcraft is installed and updated by Blizzard App. It is advised to install World of Warcraft game data outside of the Wine Prefix, so that when you want to make a fresh install of the prefix, you can just delete and recreate without losing the game data.

### **IMPORTANT:** Dependencies need to be installed first
The installer for WoW actually installs Blizzard app. Make sure you have the dependencies listed on the page there installed: [Blizzard App](https://github.com/lutris/lutris/wiki/Game:-Blizzard-App). If you do not do this, you will not be able to install World of Warcraft.

## Config.wtf Tweaks
The following tweaks should be set in Config.wtf by hand. Some of them can be set with ```/console Option <value>```

### worldPreloadNonCritical 0
This reduces loading times when switching zones. Source: [Blue Post](https://us.battle.net/forums/en/wow/topic/20749718759?page=151#post-3014)

### processAffinityMask
_**NOTE: Might not be needed anymore since the processor detection improvements in Wine Staging 3.11.**_

This CVAR controls on which cores your game runs. Normally you do not want to mess with this. But if you have Intel HyperThreading, AMD's SMT, you might try limiting your game to only 1 thread / core. For more info see [CVar_processAffinityMask](http://wowwiki.wikia.com/wiki/CVar_processAffinityMask). Changes to the setting can be done ingame with the /console command, but have no affect until you restart the game. To find out what core setup you have:

```egrep "(( id|processo).*:|^ *$)" /proc/cpuinfo```

To find out what sibling a cpu might have:

```cat /sys/devices/system/cpu/cpu*/topology/thread_siblings_list```

AMD Ryzen users can use this aswell to limit the cores the game runs on to improve performance, and perhaps paying attention to which CCX the core is limited on. Some [benchmarks](https://www.reddit.com/r/Amd/comments/5z33el/ryzen_gaming_and_thread_affinity_benchmarks/), and some [explanation](https://www.anandtech.com/show/11726/retesting-amd-ryzen-threadrippers-game-mode-halving-cores-for-more-performance).

## Streaming Error (WOW51900322)
Is an issue with your WoW cache, replace it with a copy of a clean and working Windows cache. If you don't have windows, you could try to use this: https://github.com/1thumbbmcc/wowcache.