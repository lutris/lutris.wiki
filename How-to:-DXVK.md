# What is DXVK?

[DXVK](https://github.com/doitsujin/dxvk) is a Vulkan-based compatibility layer for Direct3D 11. It allows running 3D applications on Linux using Wine.

For the current status of the project, please refer to the DXVK [wiki](https://github.com/doitsujin/dxvk/wiki).

## Requirements:

* Wine 3.5 or higher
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

## Using locally compiled DXVK

1. Place the x32 and x64 folders that you compiled in a new folder inside Lutris' DXVK folder. `~/.local/share/lutris/runtime/dxvk` 
2. Right-click game in your library > Configure > Runner options > Make sure Enable DXVK is checked > DXVK version: `foldername`

![](https://i.imgur.com/1ZlroXv.png)

## Manually updating DXVK

- Don't feel like compiling DXVK yourself and want to stick to official releases instead?
- Don't like waiting for Lutris to update to a new DXVK release?

No problem! Simply add the release number e.g. `0.54` into the text field as shown above and Lutris will download the dlls for you!

![Manually update DXVK.](https://i.imgur.com/NGxZ82E.gif)

## DXVK YouTube Playlist

- https://www.youtube.com/playlist?list=PLghCwIBikt5hqXHHlKKkA_bertuvcwjgl

## DXVK Compatibility list

The following games have shown good results with DXVK (Not all games run flawlessly)

| A-E                             | F-P                                  | Q-X                                  |
| ------------------------------- |--------------------------------------|--------------------------------------|
| ABZU                            | Fallout 4                            | Quake Champions                      |
| Agony                           | Far Cry 3                            | Quantum Break                        |
| Anno 2070                       | Far Cry 3: Blood Dragon              | Raft                                 |
| ArcheAge                        | Far Cry 4                            | Red Faction: Armageddon              |
| Arma 3                          | Far Cry 5                            | Red Faction: Guerilla                |
| ARK: Survival                   | Far Cry Primal                       | Rise of the Tomb Raider              |
| Assassin's Creed III            | F.E.A.R. 3                           | Saints Row IV                        |
| Assassin's Creed IV: Black Flag | Final Fantasy XIV                    | Seven Days Long Gone                 |
| Assassin's Creed Rogue          | Flame in the Flood                   | Session                              |
| Assassin's Creed Unity          | Grand Theft Auto V                   | Skyrim: Special Edition              |
| Assetto Corsa                   | Hearthstone: Heroes of Warcraft      | Sleeping Dogs Definitive Edition     |
| Batman Arkham Knight            | Hellblade: Senua's Sacrifice         | Sniper Elite: Nazi Zombie Army 2     |
| Batman: The Telltale Series     | Heroes of the Storm                  | Snow                                 |
| Battlefield 1                   | Homefront the Revolution             | Sonic Forces                         |
| Battlefield 3                   | Just Cause 3                         | Sword Art Online: Fatal Bullet       |
| Battlefield 4                   | Kingdom Come: Deliverance            | Tekken                               |
| Battlefield Bad Company 2       | Mad Max                              | The Crew                             |
| BeamNG.drive                    | Mass Effect Andromeda                | The Evil Within                      |
| BioShock Infinite               | Max Payne 3                          | The Evil Within 2                    |
| BioShock Remastered             | Metal Gear Solid V: Ground Zeroes    | The Solus Project                    |
| BioShock 2 Remastered           | Metal Gear Solid V: The Phantom Pain | The Witcher                          |
| Carmageddon Max Damage          | Mirror's Edge Catalyst               | Tomb Raider                          |
| Contra 2028                     | NBA 2K15                             | TT Isle Of Man                       |
| Crysis 2                        | Need for Speed: Most Wanted          | Vampyr                               |
| Crysis 3                        | Need For Speed: Payback              | Warframe                             |
| Dark Souls II: SotFS            | Need For Speed: Rivals               | Warhammer End Times: Vermintide      |
| Dark Souls III                  | Need For Speed: The Run              | Watch_Dogs                           |
| Dark Souls Remastered           | NieR: Automata                       | What Remains of Edith Finch          |
| Dead Rising 4                   | Okami HD                             | World of Warcraft                    |
| Deep Rock Galactic              | Outlast 2                            | World of Tanks                       |
| Deus Ex: Human Revolution       | Overwatch                            | World of Warships                    |
| Dirt 3                          | Path of Exile                        | Wreckfest                            |
| Dirt 4                          | Pro Evolution Soccer 2018            | Ys VIII: Lacrimosa of Dana           |
| Dragon Ball: Xenoverse 2        | Prey                                 |                                      |
| EARTH DEFENSE FORCE 4.1         | Project Cars                         |                                      |
| Elder Scrolls Online            |                                      |                                      |
| ELEX                            |                                      |                                      |
| Evolve Stage 2                  |                                      |                                      |