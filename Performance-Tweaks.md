# Performance Tweaks
Some performance tweaks you can do. They give different effects depending on what setup you have. They can have interactions with each other, for example: CSMT + GL_THREADED can work together for increased fps, but sometimes only using 1 or the other is better. The only way to figure this out, is by testing it out for yourself. Installer creators will use good defaults, but if you are obsessed and want more fps, you can tweak.

The biggest performance gain now is Wine-PBA: https://github.com/acomminos/wine-pba. Lutris has Wine-PBA enabled Wine included in the "ge" builds.

## Wine
Some tweaks you can do on the Wine side, they are set using "Wine configuration" or "Wine registry".
### Changing Windows version
Sometimes games work different if they see a different Wine version set. Change it with Wine Configuration.

### Vanilla CSMT
Command Stream Multi Threading, the implementation available since Wine 2.6, now always on since Wine 3.3. Enabled using Wine registry: `[HKEY_CURRENT_USER\Software\Wine\Direct3D] DWORD: "csmt"="0" or "1"`. There should be no reason to disable this anymore.

### Staging CSMT
Command Stream Multi Threading, the implementation in Wine Staging. Enabled using the Staging Tab in Wine configuration. This was removed from Staging in 3.5, since it is fully merged. Staging 3.6 changes the checkbox so it toggles Vanilla CSMT (the only CSMT now).

### Wine-PBA
PBA should work out of the box, but it has some 2 variables that can increase / decrease certain heap sizes if you have enough memory for them.
1. __PBA_GEO_HEAP (default: 512  
2. __PBA_CB_HEAP (default: 128 - not needed on DX9)
If you have more gpu memory, you could increase them. It can fix some issues in some games, and can make some games faster. 
NOTE: If you have rendering issues with PBA, you could switch to default staging to see if it work there. And then tweak the PBA env vars to see if you can fix it.

## NVidia GPU
If you have NVidia gpu. Environment variables can be set per game in Configure > System Options > Environment variabables. 

### __GL_THREADED_OPTIMIZATION
Allow the NVidia driver to work multi threaded. This speeds up when the drivers has a lot to do, but when your CPU is filled to the max, it can lower fps. It is standard on when the driver thinks it can improve performance. You can set it to 1 to force it on, or 0 to turn it off.

### __GL_SHADER_CACHE
Shaders have to be created on the fly on Linux, this gives stuttering. These shaders are stored in a cache. The NVidia cache has a maximum of 256mb shared across all games if you do not set anything. It is better to use a cache per game. Use __GL_SHADER_DISK_CACHE= 0 or 1 to disable / enable, and __GL_SHADER_DISK_CACHE_PATH=/path/to/location to set the location.

### __GL_YIELD
Changing the yield behavior can have effect, or simply do nothing. 
```
__GL_YIELD	Behavior
<unset>	By default, OpenGL will call sched_yield() to yield.
"NOTHING"	OpenGL will never yield.
"USLEEP"	OpenGL will call usleep(0) to yield.
```
KDE users need to use "USLEEP" for their desktop environment to avoid tearing if they have NVidia. See [Archwiki/Nvidia Troubleshooting](https://wiki.archlinux.org/index.php/NVIDIA/Troubleshooting#Avoid_screen_tearing_in_KDE_.28KWin.29). In general KDE isn't good for Nvidia with gaming it seems, it might cause very choppy experience.

### triple_buffer + vsync
Enabling triple_buffer can be done in Xorg.conf in `Section "Device"` section with `Option "TripleBuffer" "True"`. This allows vsync programs to use a third buffer. You can enable vsync in nvidia-settings or per game, by setting the ENV variable: __GL_SYNC_TO_VBLANK=1.

### Driver 390.xx
If you can, use a driver in the 390.xx range. It fixes performance issue with earlier drivers.

## AMD GPU

### mesa_glthread
Similar to nvidia, set to "true" or "false"