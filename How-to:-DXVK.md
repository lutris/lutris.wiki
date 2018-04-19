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

## Manually installing DXVK with Lutris

"What if the game I want to try doesn't have a Lutris installer available?" No problem! 

Use this handy guide to manually ready your prefix and set up DXVK with Lutris:

[![Setting up DXVK with Lutris](https://i.ytimg.com/vi/197yDmqvvao/sddefault.jpg)](https://www.youtube.com/watch?v=197yDmqvvao)

*Note: We encourage you use the Wine Steam runner rather than setting up Steam manually.

### DXVK YouTube Playlist

- https://www.youtube.com/playlist?list=PLghCwIBikt5hqXHHlKKkA_bertuvcwjgl