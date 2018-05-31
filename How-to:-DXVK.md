# What is DXVK?

[DXVK](https://github.com/doitsujin/dxvk) is a Vulkan-based compatibility layer for Direct3D 11. It allows running 3D applications on Linux using Wine.

For the current status of the project, please refer to the DXVK [wiki](https://github.com/doitsujin/dxvk/wiki).

## Requirements:

* Wine 3.5 or higher
* [Wine dependencies](https://www.gloriouseggroll.tv/how-to-get-out-of-wine-dependency-hell/)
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
* ABZU
* Anno 2070
* ArcheAge
* ArmA 3
* ARK: Survival Evolved
* Assassin's Creed III
* Assassin's Creed IV: Black Flag
* Assassin's Creed Rogue
* Assassin's Creed Unity
* Assetto Corsa
* Batman Arkham Knight
* Batman: The Telltale Series
* Battlefield 1
* Battlefield 3
* Battlefield 4
* Battlefield Bad Company 2
* BeamNG.drive
* Bioshock Infinite
* Carmageddon Max Damage
* Crysis 2
* Crysis 3
* Dark Souls 3
* Dark Souls Remastered
* Dead Rising 4
* Deep Rock Galactic
* Deus Ex: Human Revolution
* Dirt 3
* Dirt 4
* Dragon Ball: Xenoverse 2
* Elder Scrolls Online
* ELEX
* Elite Dangerous
* Evolve Stage 2
* Fallout 4
* Far Cry 3
* Far Cry 3: Blood Dragon
* Far Cry 4
* Far Cry 5
* Far Cry Primal
* F.E.A.R. 3
* Final Fantasy XIV
* Flame in the Flood
* GTA V
* Hearthstone: Heroes of Warcraft
* Hellblade: Senua's Sacrifice
* Heroes of the Storm
* Homefront the Revolution
* Just Cause 3
* Kingdom Come: Deliverance
* Mad Max
* Mass Effect Andromeda
* Max Payne 3
* Metal Gear Solid V: The Phantom Pain
* Mirror's Edge Catalyst
* Need for Speed: Most Wanted
* Need For Speed: Payback
* Need For Speed: Rivals
* NieR: Automata
* Okami HD
* Outlast 2
* Overwatch
* Path of Exile
* PES 2018
* Prey
* Project Cars
* Quake Champions
* Quantum Break
* Red Faction: Armageddon
* Red Faction: Guerilla
* Rise of the Tomb Raider
* Saints Row 4
* Seven Days Long Gone
* Session
* Skyrim: Special Edition
* Sleeping Dogs Definitive Edition
* Sniper Elite: Nazi Zombie Army 2
* Snow
* Sonic Forces
* Sword Art Online: Fatal Bullet
* Tekken 7
* The Crew
* The Evil Within
* The Evil Within 2
* The Solus Project
* The Witcher 3
* Tomb Raider
* TT Isle Of Man
* Unigine Valley Benchmark
* Warframe
* Warhammer End Times: Vermintide
* Watch_Dogs
* What Remains of Edith Finch
* World of Warcraft 
* Wreckfest
* Ys VIII: Lacrimosa of Dana

