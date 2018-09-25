# Performance Tweaks
Test for yourself!! Some installers use some of the tweaks. You should always test what works best for your own system.

## Changing Windows version
Sometimes games work different if they see a different Wine version set. Change it with "Wine Configuration".

## Wine-PBA for DX9/DX11 with OpenGL
A big performance gain for Wine DX9 and DX11 is [Wine-PBA](https://github.com/acomminos/wine-pba). If you cannot use DXVK for some reason, PBA can speed up your DX11 still. Lutris has Wine-PBA enabled Wine included in the "esync" builds. PBA should work out of the box, but it has some 2 variables that can increase / decrease certain heap sizes if you have enough memory for them.
1. __PBA_GEO_HEAP (default: 512)
2. __PBA_CB_HEAP (default: 128 - not needed on DX9)
If you have more gpu memory, you could increase them. It can fix some issues in some games, and can make some games faster. On laptops with low VRAM, you might need to lower it.

NOTE1: PBA_DISABLE=1, if it is set, means PBA is disabled, to enable PBA, set that to 0. (From esync-3.16 builds, we reverse this logic, and use PBA_ENABLE=1 to turn it on)

NOTE2: If you have rendering issues with PBA, you could switch to default staging to see if it works there. And then tweak the PBA env vars to see if you can fix it.

## DXVK
DX11 translated into Vulkan, see [How to: DXKV](https://github.com/lutris/lutris/wiki/How-to:-DXVK).

## NVidia GPU
For NVidia users. Environment variables can be set per game in Configure > System Options > Environment variabables. 

### Driver
Latest driver for NVidia helps. Right now 396.54.06 (Vulkan Beta). Though latest driver could freeze if you get too much fps, and you have flipping enabled without vsync.

### __GL_THREADED_OPTIMIZATION
Allow the NVidia driver to work multi threaded. This speeds up when the drivers has a lot to do, but when your CPU is filled to the max, it can lower fps. It is standard on when the driver thinks it can improve performance. You can set it to 1 to force it on, or 0 to turn it off.
### __GL_SHADER_CACHE
Shaders have to be created on the fly on Linux, this gives stuttering. These shaders are stored in a cache. The NVidia cache has a maximum of 128mb shared across all games if you do not set anything. It is better to use a cache per game. Use __GL_SHADER_DISK_CACHE= 0 or 1 to disable / enable, and __GL_SHADER_DISK_CACHE_PATH=/path/to/location to set the location.
### __GL_SHADER_DISK_CACHE_SKIP_CLEANUP
Unlocks the limit of 128mb shader cache size. The game will use as much cache as it needs. Use __GL_SHADER_DISK_CACHE_SKIP_CLEANUP= 0 or 1 to disable / enable.

## AMD GPU

### mesa_glthread
Similar to nvidia, set to "true" or "false", see: [Performance impact of Mesa_glthread](https://www.gamingonlinux.com/wiki/Performance_impact_of_Mesa_glthread)