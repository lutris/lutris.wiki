# The Sims 2 on Linux (Wine)
The ability to run the game is achieved by applying the patch from [wine bug report #8051](https://bugs.winehq.org/show_bug.cgi?id=8051#c161) applied to wine-3.7-staging that changes vertex shader constants to 1024, which is required by The Sims 2. This allows it to successfully launch and run quite well.

**The game is not compatible with nvidia-396 driver. Please install nvidia-390 version to be able to play it.**

## Wine dependencies needed for Origin installation:
For Origin app and The Sims 2 to properly install and work on your system, it is required to get these necessary libraries from the following list.

### System dependencies required for Origin installation:
* Arch: lib32-gnutls lib32-libldap lib32-libgpg-error lib32-libxml2 lib32-alsa-plugins lib32-sdl2 lib32-freetype2 lib32-dbus
* Ubuntu: libgnutls30:i386 libldap-2.4-2:i386 libgpg-error0:i386 libxml2:i386 libasound2-plugins:i386 libsdl2-2.0-0:i386 libfreetype6:i386 libdbus-1-3:i386

## Origin In-Game problems
In some cases, The Sims 2 may not be able to start due to Orign In-Game not working properly in Wine. To disable it, you need to open Origin>Application Settings in the top menu, then open Origin In-Game tab and uncheck "Enable Origin In-Game". This should fix the problem and allow The Sims 2 to start.

## Windowed mode
At the first launch, The Sims 2 will start in fullscreen and quite low resolution (1024:768), so for your first time, you may want to run it in a windowed mode. To do that, simply open the game preferences and in the argument area, enter `-W`.

## Known Issues
* At the moment, in the Ultimate Collection version, almost all thumbnails and family previews render incorrectly.
* Changing resolution on public lots may result in a black screen. Avoid doing that and simply change it in the town mode.
* The game may fail to launch with Origin-In-Game enabled. Please disable it in Origin's preferences to launch The Sims 2.