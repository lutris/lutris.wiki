# What is DXVK?

[DXVK](https://github.com/doitsujin/dxvk) is a Vulkan-based compatibility layer for Direct3D 11. It allows running 3D applications on Linux using Wine.

For the current status of the project, please refer to the DXVK [wiki](https://github.com/doitsujin/dxvk/wiki).

## Requirements:

* Wine 3.5 or higher
* [Wine dependencies](https://github.com/lutris/lutris/wiki/Wine:-Install-Wine-Staging) - Installing latest Wine-Staging into your system to pull in dependencies is recommended.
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
| ABZU                            | Fallout 4                            | Quake Champions                      |
| Anno 2070                       | Far Cry 3                            | Quantum Break                        |
| ArcheAge                        | Far Cry 3: Blood Dragon              | Red Faction: Armageddon              |
| Arma 3                          | Far Cry 4                            | Red Faction: Guerilla                |
| ARK: Survival                   | Far Cry 5                            | Rise of the Tomb Raider              |
| Assassin's Creed III            | Far Cry Primal                       | Saints Row 4                         |
| Assassin's Creed IV: Black Flag | F.E.A.R. 3                           | Seven Days Long Gone                 |
| Assassin's Creed Rogue          | Final Fantasy XIV                    | Session                              |
| Assassin's Creed Unity          | Flame in the Flood                   | Skyrim: Special Edition              |
| Assetto Corsa                   | Grand Theft Auto V                   | Sleeping Dogs Definitive Edition     |
| Batman Arkham Knight            | Hearthstone: Heroes of Warcraft      | Sniper Elite: Nazi Zombie Army 2     |
| Batman: The Telltale Series     | Hellblade: Senua's Sacrifice         | Snow                                 |
| Battlefield 1                   | Heroes of the Storm                  | Sonic Forces                         |
| Battlefield 3                   | Homefront the Revolution             | Sword Art Online: Fatal Bullet       |
| Battlefield 4                   | Just Cause 3                         | Tekken 7                             |
| Battlefield Bad Company 2       | Kingdom Come: Deliverance            | The Crew                             |
| BeamNG.drive                    | Mad Max                              | The Evil Within                      |
| BioShock Infinite               | Mass Effect Andromeda                | The Evil Within 2                    |
| BioShock Remastered             | Max Payne 3                          | The Solus Project                    |
| BioShock 2 Remastered           | Metal Gear Solid V: Ground Zeroes    | The Witcher 3                        |
| Carmageddon Max Damage          | Metal Gear Solid V: The Phantom Pain | Tomb Raider                          |
| Contra 2028                     | Mirror's Edge Catalyst               | TT Isle Of Man                       |
| Crysis 2                        | NBA 2K15                             | Warframe                             |
| Crysis 3                        | Need for Speed: Most Wanted          | Warhammer End Times: Vermintide      |
| Dark Souls II: SotFS            | Need For Speed: Payback              | Watch_Dogs                           |
| Dark Souls III                  | Need For Speed: Rivals               | What Remains of Edith Finch          |
| Dark Souls Remastered           | Need For Speed: The Run              | World of Warcraft                    |
| Dead Rising 4                   | NieR: Automata                       | World of Tanks                       |
| Deep Rock Galactic              | Okami HD                             | World of Warships                    |
| Deus Ex: Human Revolution       | Outlast 2                            | Wreckfest                            |
| Dirt 3                          | Overwatch                            | Ys VIII: Lacrimosa of Dana           |
| Dirt 4                          | Path of Exile                        |                                      |
| Dragon Ball: Xenoverse 2        | Pro Evolution Soccer 2018            |                                      |
| EARTH DEFENSE FORCE 4.1         | Prey                                 |                                      |
| Elder Scrolls Online            | Project Cars                         |                                      |
| ELEX                            |                                      |                                      |
| Elite Dangerous                 |                                      |                                      |
| Evolve Stage 2                  |                                      |                                      |