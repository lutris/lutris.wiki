# Overwatch on Linux (Wine)
Works fully under Linux now, with a performance hit from translating DX11 into OpenGL or Vulkan (with DXVK).

## Wine
Use Wine 3.5 or higher. Use "ge-3.6" for PBA. DXVK works fully starting with v0.53.

## GPU
Works with NVidia/AMD, Intel won't work.
* OpenGL: Requires OpenGL 4.5 or higher. Check with glxinfo | grep version (glxinfo command from mesa-demos package).

### Nvidia
* Requires Vulkan 32/64 bit installed for DXVK. Newest Nvidia drivers 396.24.02 (vulkan beta).

### AMD
The options right now are: 
1) Wine 3.3-pba with MESA_GL_VERSION_OVERRIDE=4.0COMPAT. Anything over 3.3 can't be used until the pink bug in mesa gets fixed (for which I can't find a bug report so idk - someone find it and edit this page)
2) Latest wine with DXVK, but only with llvm 5.x.x because with 6 Overwatch hangs (https://github.com/doitsujin/dxvk/issues/252)



## Blizzard App
Blizzard App will be installed when you install Overwatch from: https://lutris.net/games/overwatch/. Make sure you have the dependencies for Blizzard App installed, see: [Blizzard App](https://github.com/lutris/lutris/wiki/Game:-Blizzard-App). You use Blizzard App to install/update/start Overwatch.

## Known issues 
* Starting from Blizzard App crashes the game - Disable streaming in Blizzard App
* Roadhog gun glare - Just go to hero gallery and change skin, check if the weapon glows.
* If you find the game to run slow, set everything to LOW/OFF and set Render Scale to 100% or lower.
* Some people have issues with the mouse/camera moving by itself or stuck looking up/down and spinning. This is due to the window size not matching the game's aspect ratio. You can solve this by resizing the window manually. For example, a 16:9 user can run the game in windowed mode via wmctrl -r Overwatch -e 0,180,140,1792,1008

# OLD STUFF - WILL BE REMOVED IN TIME - SOME STUFF OUTDATED
Warning, please note:

> Overwatch tries to detect cheaters. Blizzard may decide that running Overwatch under wine is verboten and ban you; you have been warned.
>
> There is a good chance that when Overwatch is updated, it will stop working under wine. Even if this works for you currently, that is not a guarantee of future performance.
>
>Until DirectX 11 support in wine is complete, there are several graphical glitches and the frame rate may be horrible. Some of these issues are known and some are unknown.

[Read more](https://bitbucket.org/awesie/wine-overwatch/src/overwatch/OVERWATCH)

Not directly Overwatch related, but here is Blizzard's reply regarding Diablo 3 Wine players getting banned for using Wine:
>We’ve extensively tested for false positive situations, including replicating system setups for those who have posted claiming they were banned unfairly. We’ve not found any situations that could produce a false positive, have found that the circumstances for which they were banned were clear and accurate, and we are extremely confident in our findings.
>
> Playing the game on Linux, although not officially supported, will not get you banned – cheating will.

[Source](https://us.battle.net/forums/en/d3/topic/5978861022?page=21#post-402)

[WineHQ bug report](https://bugs.winehq.org/show_bug.cgi?id=40479)
[Wine fork with Overwatch patches](https://bitbucket.org/awesie/wine-overwatch/src/overwatch/OVERWATCH)
[Wine Staging plus the Overwatch patches](https://github.com/gamax92/wine-overwatch) (this is what Lutris build is based on)
Patches are created by Andrew Wesie [@zoaedk](https://twitter.com/zoaedk)

Lutris installers (maintained by djazz):
https://lutris.net/games/battlenet/
https://lutris.net/games/overwatch/

Get help (ask djazz):
* IRC: [#lutris on Freenode](https://kiwiirc.com/client/irc.freenode.org/?&theme=cli#lutris)
* Discord: [#lutris on Linux_Gamers_Group](https://discord.gg/fWxBm7G)

[HexDSL](http://hexdsl.co.uk)'s introduction YouTube video on Overwatch with Wine:

[![Overwatch on Linux (Wine)](https://img.youtube.com/vi/QRN4zx05qGw/0.jpg)](https://www.youtube.com/watch?v=QRN4zx05qGw "Overwatch on Linux (Wine)")

Gameplay by djazz: [Overwatch on Linux (Wine) - Play vs AI - Ultra settings ](https://www.youtube.com/watch?v=9pUWnVA5_CY)

## Known issues (and workarounds)
### Overwatch in-game:
* Jittery mouse: Always run "killall Battle.net.exe Agent.exe" after you start Overwatch. It solves a lot of problems.
* Performance is __much__ worse than on Windows!
* For AMD use Overwatch 2.16 runner. Works with nvidia driver. Does not work with Intel.
* For Nvidia use 390.25, it gives 50% more fps then 384 series.
* First few games you will be filling a shader cache, this gives stutter, just play it gets better.
* requires OpenGL 4.5 or higher. Check with `glxinfo | grep version` (glxinfo command from mesa-demos package)
* If you see a lot of black or broken textures, set Texture Quality to LOW!
* If you find the game to run slow, set everything to LOW/OFF and set Render Scale to 100% or lower.
* Upon death or highlight intros your screen might become all black. Something that seem to solve this is disabling kill cam (or press spacebar when you die to spectate someone on your team before respawning).
* Mei's icewall causes white bloom across your display if you don't have everything on LOW.
* Framerate drops when there are many players in the game/on screen.
* Some people have issues with the mouse/camera moving by itself or stuck looking up/down and spinning. This is due to the window size not matching the game's aspect ratio. 
You can solve this by resizing the window manually. For example, a 16:9 user can run the game in windowed mode via ``` wmctrl -r Overwatch -e 0,180,140,1792,1008 ```
* For some it freezes shortly after starting the game or changing visual settings from the in-game menu. Try changing the ```WindowMode``` setting in the settings ini file.
* Golden weapons may not appear correctly


### Blizzard App & Lutris installer issues:
* To debug installation of Blizzard App / Overwatch close all Lutris windows and run in terminal: `lutris -d <installer uri>`
  Example: `lutris -d lutris:overwatch-installer`
  Take note of Wine's `err:` messages and other messages outputted by Lutris.
* If you can't log in to Blizzard App, try disabling the Lutris Runtime in Lutris settings. Alternatively, use the `Standalone version` installer of Overwatch (a last resort option!) This let's you install Overwatch without a Blizzard account, and you can login directly in Overwatch. Note that it will connect to Americas (US) region only!
* Make sure you have the listed dependencies (listed below) installed on your system! (TODO: Include these in Lutris Runtime)


## Notes

__System dependencies:__
_TODO: More are probably required_
```
Arch: lib32-gnutls lib32-libldap lib32-libgpg-error lib32-sqlite
Ubuntu: libgnutls30:i386 libldap:i386 libgpg-error0:i386 sqlite3:i386
```
On Gentoo, make sure you have sqlite and p11-kit and enable abi_x86_32 for those libs.
