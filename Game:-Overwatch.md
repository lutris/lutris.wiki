# Overwatch on Linux (Wine)

**AS OF MARCH 21st, THE LATEST OVERWATCH PATCH HAVE CAUSED IT TO NOT START IN WINE ANYMORE. STAY TUNED.**

## Information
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
* Performance is __much__ worse than on Windows!
* No rendering on AMD graphics. Only confirmed to work with nvidia (closed source driver) so far.
* (Probably) requires OpenGL 4.5. Check with `glxinfo | grep version` (glxinfo command from mesa-demos package)
* If you see a lot of black or broken textures, set Texture Quality to LOW!
* When spawning the mouse loses lock, refocus game window to fix (alt-tab out and in). [Possibly related Wine bug.](https://bugs.winehq.org/show_bug.cgi?id=27232)
* Some sound effects stop working after they have been triggered for the first time, most notably weapon sounds.  This causes for example Bastion's rifle & minigun to be completely silent after first shot.
* If you find the game to run slow, set everything to LOW/OFF and set Render Scale to 100% or lower.
* Upon death your screen might become all black. Something that seem to solve this is disabling kill cam (or press spacebar when you die to spectate someone on your team before respawning).
* Mei's icewall causes white bloom across your display if you don't have everything on LOW.
* Framerate drops when there are many players in the game/on screen.
* Some people have issues with the mouse/camera moving by itself or stuck looking up/down and spinning.
* For some it freezes shortly after starting the game

### Battlenet & Lutris installer issues:
* To debug installation of Battlenet / Overwatch close all Lutris windows and run in terminal: `lutris -d <installer uri>`
  Example: `lutris -d lutris:overwatch-installer`
  Take note of Wine's `err:` messages and other messages outputted by Lutris.
* If you can't log in to Battlenet, try disabling the Lutris Runtime in Lutris settings. Alternatively, use the `Standalone version` installer of Overwatch (a last resort option!) This let's you install Overwatch without a Battlenet account, and you can login directly in Overwatch. Note that it will connect to Americas (US) region only!
* If you can't install Battlenet with the Overwatch `Installer version`, try install Battlenet from [here](https://lutris.net/games/battlenet/) first and then use the `Battle.net version` installer from the Lutris Overwatch page.
* Make sure you have the listed dependencies (listed below) installed on your system! (TODO: Include these in Lutris Runtime)


## Notes

__System dependencies:__
_TODO: More are probably required_
```
Arch: lib32-gnutls lib32-libldap lib32-libgpg-error
Ubuntu: libgnutls30:i386 libldap:i386 libgpg-error0:i386
```
