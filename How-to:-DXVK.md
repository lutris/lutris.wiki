# What is DXVK?

[DXVK](https://github.com/doitsujin/dxvk) is a Vulkan-based compatibility layer for Direct3D 11. It allows running 3D applications on Linux using Wine.

For the current status of the project, please refer to the DXVK [wiki](https://github.com/doitsujin/dxvk/wiki).

## Requirements:

* Wine 3.5 or higher
* [Wine dependencies](https://github.com/lutris/lutris/wiki/Wine:-Install-Wine-Staging) - Installing latest [Wine-Staging](https://github.com/lutris/lutris/wiki/Wine:-Install-Wine-Staging) into your system to pull in dependencies is recommended.
* [Vulkan capable GPU](https://en.wikipedia.org/wiki/Vulkan_(API)#Compatibility)

## Installing Vulkan:

#### Arch (Antegros/Manjaro):

Please refer to the [Arch wiki](https://wiki.archlinux.org/index.php/Vulkan#Installation) on how to install Vulkan.

#### Ubuntu:

- Nvidia:

      sudo apt install libvulkan1 libvulkan1:i386 

- AMD:

      sudo apt install mesa-vulkan-drivers mesa-vulkan-drivers:i386

## Using locally compiled DXVK

1. Place the x32 and x64 folders that you compiled in a new folder inside Lutris' DXVK folder. `~/.local/share/lutris/runtime/dxvk` 
2. Right-click game in your library > Configure > Runner options > Make sure Enable DXVK is checked > DXVK version: `foldername`

![](https://i.imgur.com/AcwbivL.png)

## Manually updating DXVK

- Don't feel like compiling DXVK yourself and want to stick to official releases instead?
- Don't like waiting for Lutris to update to a new DXVK release? 

No problem! Simply add the release number e.g. `0.53` into the text field as shown above and Lutris will download the dlls for you!

## DXVK YouTube Playlist

- https://www.youtube.com/playlist?list=PLghCwIBikt5hqXHHlKKkA_bertuvcwjgl

## DXVK Compatibility list

The following games have shown good results with DXVK (Not all games run flawlessly)

| A-E                             | F-P                                  | Q-X                                  |
| ------------------------------- |--------------------------------------|--------------------------------------|
| ABZU                            | Just Cause 3                         | Quake Champions                      |
| Anno 2070                       | Kingdom Come: Deliverance            | Quantum Break                        |
| ArcheAge                        | Mad Max                              | Red Faction: Armageddon              |
| Arma 3                          | Mass Effect Andromeda                | Red Faction: Guerilla                |
| ARK: Survival                   | Max Payne 3                          | Rise of the Tomb Raider              |
| Assassin's Creed III            | Metal Gear Solid V: Ground Zeroes    | Saints Row 4                         |
| Assassin's Creed IV: Black Flag | Metal Gear Solid V: The Phantom Pain | Seven Days Long Gone                 |
| Assassin's Creed Rogue          | Mirror's Edge Catalyst               | Session                              |
| Assassin's Creed Unity          | NBA 2K15                             | Skyrim: Special Edition              |
| Assetto Corsa                   | Need for Speed: Most Wanted          | Sleeping Dogs Definitive Edition     |
| Batman Arkham Knight            | Need For Speed: Payback              | Sniper Elite: Nazi Zombie Army 2     |
| Batman: The Telltale Series     | Need For Speed: Rivals               | Snow                                 |
| Battlefield 1                   | NieR: Automata                       | Sonic Forces                         |
| Battlefield 3                   | Okami HD                             | Sword Art Online: Fatal Bullet       |
| Battlefield 4                   | Outlast 2                            | Tekken 7                             |
| Battlefield Bad Company 2       | Overwatch                            | The Crew                             |
| BeamNG.drive                    | Path of Exile                        | The Evil Within                      |
| BioShock Infinite               | Pro Evolution Soccer 2018            | The Evil Within 2                    |
| BioShock Remastered             | Prey                                 | The Solus Project                    |
| BioShock 2 Remastered           | Project Cars                         | The Witcher 3                        |
| Carmageddon Max Damage          | Fallout 4                            | Tomb Raider                          |
| Contra 2028                     | Far Cry 3                            | TT Isle Of Man                       |
| Crysis 2                        | Far Cry 3: Blood Dragon              | Warframe                             |
| Crysis 3                        | Far Cry 4                            | Warhammer End Times: Vermintide      |
| Dark Souls 3                    | Far Cry 5                            | Watch_Dogs                           |
| Dark Souls Remastered           | Far Cry Primal                       | What Remains of Edith Finch          |
| Dead Rising 4                   | F.E.A.R. 3                           | World of Warcraft                    |
| Deep Rock Galactic              | Final Fantasy XIV                    | World of Tanks                       |
| Deus Ex: Human Revolution       | Flame in the Flood                   | World of Warships                    |
| Dirt 3                          | Grand Theft Auto V                   | Wreckfest                            |
| Dirt 4                          | Hearthstone: Heroes of Warcraft      | Ys VIII: Lacrimosa of Dana           |
| Dragon Ball: Xenoverse 2        | Hellblade: Senua's Sacrifice         |                                      |
| EARTH DEFENSE FORCE 4.1         | Heroes of the Storm                  |                                      |
| Elder Scrolls Online            | Homefront the Revolution             |                                      |
| ELEX                            |                                      |                                      |
| Elite Dangerous                 |                                      |                                      |
| Evolve Stage 2                  |                                      |                                      |