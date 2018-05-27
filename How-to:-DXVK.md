# What is DXVK?

[DXVK](https://github.com/doitsujin/dxvk) is a Vulkan-based compatibility layer for Direct3D 11. It allows running 3D applications on Linux using Wine.

For the current status of the project, please refer to the DXVK [wiki](https://github.com/doitsujin/dxvk/wiki).

## Requirements:

* Wine 3.5 or higher
* [Wine dependencies](https://www.gloriouseggroll.tv/how-to-get-out-of-wine-dependency-hell/)
* [Vulkan capable GPU](https://en.wikipedia.org/wiki/Vulkan_(API)#Compatibility)

## Installing Vulkan:

Arch (Antegros/Manjaro):

Please refer to the [Arch wiki](https://wiki.archlinux.org/index.php/Vulkan#Installation) on how to install Vulkan.

Debian:

    sudo apt install

Fedora:

    sudo dnf install

Solus:

    sudo eopkg install

Ubuntu:

    sudo apt install libvulkan1 libvulkan1:i386 libvulkan-dev libvulkan-dev:i386 mesa-vulkan-drivers mesa-vulkan-drivers:i386 vulkan-utils

## Using locally compiled DXVK

1. Place the x32 and x64 folders that you compiled in a new folder inside Lutris' DXVK folder. `~/.local/share/lutris/runtime/dxvk` 
2. Right-click game in your library > Configure > Runner options > Make sure Enable DXVK is checked > DXVK version: `foldername`

![](https://i.imgur.com/AcwbivL.png)

### DXVK YouTube Playlist

- https://www.youtube.com/playlist?list=PLghCwIBikt5hqXHHlKKkA_bertuvcwjgl