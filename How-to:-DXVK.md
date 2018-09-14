# What is DXVK?

[DXVK](https://github.com/doitsujin/dxvk) is a Vulkan-based compatibility layer for Direct3D 11. It allows running 3D applications on Linux using Wine.

For the current status of the project, please refer to the DXVK [wiki](https://github.com/doitsujin/dxvk/wiki).

## Requirements:

* Wine >= 3.5
* [Wine dependencies](https://github.com/lutris/lutris/wiki/Wine) - Installing latest Wine-Staging into your system to pull in dependencies is recommended.
* [Vulkan capable GPU](https://en.wikipedia.org/wiki/Vulkan_(API)#Compatibility)
* [Driver supported by DXVK](https://github.com/doitsujin/dxvk/wiki/Driver-support). With AMD, you can check which driver is used by running `lspci -k`. If it says that the driver in use is `radeon`, your system **will not** be able to use DXVK.
* Vulkan Loader, both 64-bit **and 32-bit** . Installation instruction are right below.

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

- Don't feel like compiling DXVK yourself and prefer to stick to official releases instead?
- Does Lutris not provide the release version you want to use?

No problem! Simply type [the release number](https://github.com/doitsujin/dxvk/releases), e.g. `0.63`, into the text field and Lutris will download the dlls for you.

![Manually update DXVK.](https://i.imgur.com/5UIXDty.gif)

**Minimum requirements for DXVK 0.60+:**

- Nvidia 396.24.02*
- Mesa 18.1.2
- Wine >= 3.10

**Nvidia driver 396.45 is missing a Vulkan extension and because of this using anything lower than 0.63 for DXVK will not work.*

## DXVK Extras

#### DXVK YouTube Playlist:

https://www.youtube.com/playlist?list=PLghCwIBikt5hqXHHlKKkA_bertuvcwjgl

#### Available DXVK Lutris Installers\*:

https://lutris.net/games/?q=DXVK&search-installers=on

\*Disclaimer: Not all games listed are playable.