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

      sudo pacman -S vulkan-radeon lib32-vulkan-radeon

- Nvidia:

      sudo pacman -S vulkan-icd-loader lib32-vulkan-icd-loader


#### Ubuntu:


- AMD:

      sudo apt install mesa-vulkan-drivers mesa-vulkan-drivers:i386

- Nvidia:

      sudo apt install libvulkan1 libvulkan1:i386 

## Using Locally Compiled DXVK

**Warning! You must use Wine >= 3.10 if using DXVK [f8650c1](https://github.com/doitsujin/dxvk/commit/f8650c1c9f6ad39fb32bfa552248c7136f7be4df) or higher.**

1. Place the x32 and x64 folders that you compiled in a new folder inside Lutris' DXVK folder. `~/.local/share/lutris/runtime/dxvk` 
2. Right-click game in your library > Configure > Runner options > Make sure Enable DXVK is checked > DXVK version: `foldername`

![](https://i.imgur.com/1ZlroXv.png)

## Manually Updating DXVK

- Don't feel like compiling DXVK yourself and want to stick to official releases instead?
- Don't like waiting for Lutris to update to a new DXVK release?

No problem! Simply add the release number e.g. `0.54` into the text field as shown above and Lutris will download the dlls for you!

![Manually update DXVK.](https://i.imgur.com/NGxZ82E.gif)

## DXVK YouTube Playlist

- https://www.youtube.com/playlist?list=PLghCwIBikt5hqXHHlKKkA_bertuvcwjgl

## DXVK Compatibility List

- https://github.com/doitsujin/dxvk/wiki/Game-compatibility

## Available DXVK Lutris Installers

| Game                                                                                                                |
| --------------------------------------------------------------------------------------------------------------------|
| [Ancestors Legacy](https://lutris.net/games/ancestors-legacy/)                                                      |
| [ArcheAge](https://lutris.net/games/archeage/)                                                                      |
| [Assetto Corsa](https://lutris.net/games/assetto-corsa/)                                                            |
| [Battlefield 1](https://lutris.net/games/battlefield-1/)                                                            |
| [Battlefield 3](https://lutris.net/games/battlefield-3/)                                                            |
| [Battlefield 4](https://lutris.net/games/battlefield-4/)                                                            |
| [Contra 2028](https://lutris.net/games/contra-2028/)                                                                |
| [Dark Souls II: Scholar of the First Sin](https://lutris.net/games/dark-souls-ii-scholar-of-the-first-sin/)         |
| [Dark Souls III](https://lutris.net/games/dark-souls-iii/)                                                          |
| [Dark Souls Remastered](https://lutris.net/games/dark-souls-remastered/)                                            |
| [Deep Rock Galactic](https://lutris.net/games/deep-rock-galactic/)                                                  |
| [Deus Ex: Human Revolution - Director's Cut](https://lutris.net/games/deus-ex-human-revolution-directors-cut/)      |
| [Diablo III](https://lutris.net/games/diablo-iii/)                                                                  |
| [Dirt 3 Complete Edition](https://lutris.net/games/dirt-3-complete-edition/)                                        |
| [Dirt 4](https://lutris.net/games/dirt-4/)                                                                          |
| [Dishonored 2](https://lutris.net/games/dishonored-2/)                                                              |
| [EARTH DEFENSE FORCE 4.1](https://lutris.net/games/earth-defense-force-41-the-shadow-of-new-despair/)               |
| [ELEX](https://lutris.net/games/elex/)                                                                              |
| [Fallout 4](https://lutris.net/games/fallout-4/)                                                                    |
| [Far Cry 3](https://lutris.net/games/far-cry-3/)                                                                    |
| [Far Cry 3: Blood Dragon](https://lutris.net/games/far-cry-3-blood-dragon/)                                         |
| [Far Cry 4](https://lutris.net/games/far-cry-4/)                                                                    |
| [Far Cry Primal](https://lutris.net/games/far-cry-primal/)                                                          |
| [Grand Theft Auto V](https://lutris.net/games/grand-theft-auto-v/)                                                  |
| [Hearthstone: Heroes of Warcraft](https://lutris.net/games/hearthstone-heroes-of-warcraft/)                         |
| [Hellblade: Senua's Sacrifice](https://lutris.net/games/hellblade-senuas-sacrifice/)                                |
| [Heroes of the Storm](https://lutris.net/games/heroes-of-the-storm/)                                                |
| [Just Cause 3](https://lutris.net/games/just-cause-3/)                                                              |
| [Kingdom Come: Deliverance](https://lutris.net/games/kingdom-come-deliverance/)                                     |
| [Mass Effect Andromeda](https://lutris.net/games/mass-effect-andromeda/)                                            |
| [Max Payne 3](https://lutris.net/games/max-payne-3/)                                                                |
| [Metal Gear Solid V: The Phantom Pain](https://lutris.net/games/metal-gear-solid-v-the-phantom-pain/)               |
| [Mirror's Edge Catalyst](https://lutris.net/games/mirrors-edge-catalyst/)                                           |
| [NBA 2K15](https://lutris.net/games/nba-2k15/)                                                                      |
| [Need For Speed: Payback](https://lutris.net/games/need-for-speed-payback/)                                         |
| [NieR: Automata](https://lutris.net/games/nierautomata/)                                                            |
| [Overwatch](https://lutris.net/games/overwatch/)                                                                    |
| [Path of Exile](https://lutris.net/games/path-of-exile/)                                                            |
| [Prey](https://lutris.net/games/prey-2017/)                                                                         |
| [Project Cars](https://lutris.net/games/project-cars/)                                                              |
| [Quake Champions](https://lutris.net/games/quake-champions/)                                                        |
| [Quantum Break](https://lutris.net/games/quantum-break/)                                                            |
| [Realm Royale](https://lutris.net/games/realm-royale/)                                                              |
| [Session Demo v002](https://lutris.net/games/session/)                                                              |
| [Skyrim: Special Edition](https://lutris.net/games/the-elder-scrolls-v-skyrim-special-edition/)                     |
| [Sleeping Dogs Definitive Edition](https://lutris.net/games/sleeping-dogs-definitive-edition/)                      |
| [Snow](https://lutris.net/games/snow/)                                                                              |
| [Totally Accurate Battlegrounds](https://lutris.net/games/totally-accurate-battlegrounds/)                          |
| [The Solus Project](https://lutris.net/games/the-solus-project/)                                                    |
| [The Witcher 3](https://lutris.net/games/the-witcher-3-wild-hunt/)                                                  |
| [Titanfall 2](https://lutris.net/games/titanfall-2/)                                                                |
| [Vampyr](https://lutris.net/games/vampyr/)                                                                          |
| [World of Warcraft](https://lutris.net/games/world-of-warcraft/)                                                    |
| [World of Tanks](https://lutris.net/games/world-of-tanks/)                                                          |
| [World of Warships](https://lutris.net/games/world-of-warships/)                                                    |