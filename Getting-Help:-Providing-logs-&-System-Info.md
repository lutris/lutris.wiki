# TLDR
1. Output of `lutris -d`
2. Neofetch
3. Right-click the game in lutris > Configure > Runner options > Output debugging info > Enabled. -> Output of Lutris > Game > View last game's log or run in in terminal and sent the output of terminal.

Sent it via pastebin.com or simmilar service!

# Providing info
We cannot help you if you don't provide logs or your system info. Things like distro version, desktop environment, window manager, and graphics card/driver help us narrow down the issue you're having. Use [neofetch](https://github.com/dylanaraps/neofetch) to gather this information.

We can't guess your problems from vague descriptions and/or screenshots alone. Adding a screenshot is fine, and sometimes helps to diagnose the problem, but that is usually only if we have seen the problem before.

## Lutris debugging output
To get output of an installation start Lutris through the terminal with `lutris -d`. When you install a game the terminal will contain information about the installation. Copy the logs to https://paste.ubuntu.com and post your link along with your issue to the forums or our Discord channel.

## Debugging output for a game
Logs can be found through the menubar > Game > View last game's log.

For Wine and Wine Steam you need to enable this manually:

- Right-click the game > Configure > Runner options > Output debugging info > Enabled.