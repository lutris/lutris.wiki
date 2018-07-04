# What is DXVK?

[DXVK](https://github.com/doitsujin/dxvk) is a Vulkan-based compatibility layer for Direct3D 11. It allows running 3D applications on Linux using Wine.

For the current status of the project, please refer to the DXVK [wiki](https://github.com/doitsujin/dxvk/wiki).

## Requirements:

* Wine >= 3.5
* [Wine dependencies](https://github.com/lutris/lutris/wiki/Wine:-Install-Wine-Staging) - Installing latest Wine-Staging into your system to pull in dependencies is recommended.
* [Vulkan capable GPU](https://en.wikipedia.org/wiki/Vulkan_(API)#Compatibility)

## Installing Vulkan:

#### Arch (Antegros/Manjaro):

- AMD:

      sudo pacman -S vulkan-radeon lib32-vulkan-radeon lib32-vulkan-icd-loader

- Nvidia:

      sudo pacman -S vulkan-icd-loader lib32-vulkan-icd-loader


#### Ubuntu:


- AMD:

      sudo apt install mesa-vulkan-drivers mesa-vulkan-drivers:i386

- Nvidia:

      sudo apt install libvulkan1 libvulkan1:i386 

## Using Locally Compiled DXVK and Nightly Builds

**Warning! You must use Wine >= 3.10 if using latest DXVK.**

1. Place the x32 and x64 folders that you compiled in a new folder inside Lutris' DXVK folder. `~/.local/share/lutris/runtime/dxvk` 
2. Right-click game in your library > Configure > Runner options > Make sure Enable DXVK is checked > DXVK version: `foldername`

![](https://i.imgur.com/1ZlroXv.png)

## Manually Updating DXVK

- Don't feel like compiling DXVK yourself and want to stick to official releases instead?
- Does Lutris not have the release version you want to use?

No problem! Simply add the release number, e.g. `0.60`, into the text field and Lutris will download the dlls for you!

**Note: If using `0.60` it is required to use the latest available GPU drivers along with Wine >= 3.10.*

![Manually update DXVK.](https://i.imgur.com/St2v8xs.gif)

## DXVK Extras

#### DXVK YouTube Playlist:

https://www.youtube.com/playlist?list=PLghCwIBikt5hqXHHlKKkA_bertuvcwjgl

#### Available DXVK Lutris Installers\*:

https://lutris.net/games/?q=DXVK&search-installers=on

\*Disclaimer: Not all games listed are playable.