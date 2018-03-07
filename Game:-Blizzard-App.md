# Dependencies for Blizzard App

## System dependencies for fixing rendering errors:
* Arch: ttf-ms-fonts
* Ubuntu: ttf-mscorefonts-installer

## System dependencies required for Battle.net online access:
* Arch: lib32-gnutls lib32-libldap lib32-libgpg-error
* Ubuntu: libgnutls30:i386 libldap-2.4.2:i386 libgpg-error0:i386

# Blizzard App is evil

Yes, well, only under Wine Staging 2.18 to 2.21 due to a bug. It doesn't shut down cleanly, and keeps trying to grab mouse input. That shows in Blizzard games with trouble turning your camera, or in Hearthstone by having trouble clicking cards. So for now the workaround is running the following in a terminal after you start a game:

`killall Battle.net.exe Agent.exe`

