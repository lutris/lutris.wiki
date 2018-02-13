# Blizzard App is evil

Yes, well, only under Wine Staging 2.18 to 2.21 due to a bug. It doesn't shut down cleanly, and keeps trying to grab mouse input. That shows in Blizzard games with trouble turning your camera, or in Hearthstone by having trouble clicking cards. So for now the workaround is running the following in a terminal after you start a game:

`killall Battle.net.exe Agent.exe`

