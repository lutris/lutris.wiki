# What is DXVK?

[DXVK](https://github.com/doitsujin/dxvk) is a Vulkan-based compatibility layer for Direct3D 11. It allows running 3D applications on Linux using Wine.

For the current status of the project, please refer to the DXVK [wiki](https://github.com/doitsujin/dxvk/wiki).

## Requirements:

- Wine >= 3.10
- [Wine dependencies](https://github.com/lutris/lutris/wiki/Wine-Dependencies) - Wine Staging is recommended
- [Vulkan capable GPU](https://en.wikipedia.org/wiki/Vulkan_(API)#Compatibility) - Note for Intel iGPU users: Only Skylake, Kaby Lake, and Coffee Lake offer full Vulkan support. Anything older is only partial. Although some games might work nothing is guaranteed.
- [Driver supported by DXVK.](https://github.com/doitsujin/dxvk/wiki/Driver-support)
- Vulkan loader, **both** 64-bit and 32-bit.

## Getting supported drivers:

To install supported drivers and Vulkan, follow this guide: [Installing drivers](https://github.com/lutris/lutris/wiki/Installing-drivers)

It's **required** to make DXVK work.

## Other information:

#### Common issues when using DXVK:

https://github.com/doitsujin/dxvk/wiki/Common-issues

#### DXVK YouTube Playlist:

https://www.youtube.com/playlist?list=PLghCwIBikt5hqXHHlKKkA_bertuvcwjgl

#### Available DXVK Lutris Installers\*:

https://lutris.net/games/?q=dxvk%3A+true&search-installers=on

_\*Disclaimer: Not all games listed are playable._