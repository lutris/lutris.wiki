# What is DXVK?

[DXVK](https://github.com/doitsujin/dxvk) is a Vulkan-based compatibility layer for Direct3D 11. It allows running 3D applications on Linux using Wine.

For the current status of the project, please refer to the DXVK [wiki](https://github.com/doitsujin/dxvk/wiki).

## Requirements:

- Wine >= 3.10
- [Wine dependencies](https://github.com/lutris/lutris/wiki/Wine) - Installing latest Wine-Staging into your system to pull in dependencies is recommended.
- [Vulkan capable GPU](https://en.wikipedia.org/wiki/Vulkan_(API)#Compatibility)
- [Driver supported by DXVK.](https://github.com/doitsujin/dxvk/wiki/Driver-support) With AMD you can check which driver is used by running <br> `lspci -k`. If it shows `radeon` your system **will not** be able to use DXVK.
- Vulkan loader 64-bit and 32-bit

## Installing Vulkan:

#### Arch (Antegros/Manjaro):

- Enable multilib: 

  https://wiki.archlinux.org/index.php/official_repositories#Enabling_multilib

- AMD:

      sudo pacman -S vulkan-radeon lib32-vulkan-radeon lib32-vulkan-icd-loader

- Nvidia:

      sudo pacman -S vulkan-icd-loader lib32-vulkan-icd-loader


#### Ubuntu:

- Enable 32-bit architecture:

      sudo dpkg --add-architecture i386

- AMD:

      sudo apt install mesa-vulkan-drivers mesa-vulkan-drivers:i386

- Nvidia:

      sudo apt install libvulkan1 libvulkan1:i386 

## Using Locally Compiled DXVK and Nightly Builds

1. Place the x32 and x64 folders that you compiled in a new folder inside Lutris' DXVK folder. `~/.local/share/lutris/runtime/dxvk` 
2. Right-click game in your library > Configure > Runner options > Make sure Enable DXVK is checked > DXVK version: `foldername`

![](https://i.imgur.com/1ZlroXv.png)

## DXVK Extras

#### DXVK YouTube Playlist:

https://www.youtube.com/playlist?list=PLghCwIBikt5hqXHHlKKkA_bertuvcwjgl

#### Available DXVK Lutris Installers\*:

https://lutris.net/games/?q=DXVK&search-installers=on

\*Disclaimer: Not all games listed are playable.