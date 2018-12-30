# TLDR
1. Output of `lutris -d`
2. Neofetch
3. Output `glxinfo | grep OpenGL`(may require installation of additional package) and additionally `nvidia-smi` (Nvidia-only)
4. Output of `vulkaninfo` if the game uses DXVK (may require installation of additional package).
5. Right-click the game in your Lutris library > Configure > Runner options > Output debugging info > Enabled, then run it again. Output log can be found through Menubar > Game > View last game's log
6. Optionally, a screenshot.

Send it via https://paste.ubuntu.com or a similar service.

# Providing info

We cannot help you if you don't provide logs or your system info. Things like distro version, desktop environment, window manager, and graphics card/driver help us narrow down the issue you're having. Use [neofetch](https://github.com/dylanaraps/neofetch) to gather this information.

We can't guess your problems from vague descriptions and/or screenshots alone. Adding a screenshot is fine, and sometimes helps to diagnose the problem, but that is usually only if we have seen the problem before.

When you're done gathering the information, preferably copy and paste it to https://paste.ubuntu.com and post your link along with your issue to [our Discord channel on LGG server](https://discord.gg/C3uJjRD) or Lutris forums.


## Lutris debugging output

To get output of an installation start Lutris through the terminal with `lutris -d`. When you install a game, the terminal will contain information about the installation. 
## Graphics information
To provide information about your graphics, drivers, etc, execute `glxinfo | grep OpenGL`. (`mesa-utils` on Ubuntu or `mesa-demos` on Arch is needed), and also `nvidia-smi` if you have Nvidia graphics. Copy the output.<br.
Additionally, if the game uses DXVK, also provide output of `vulaninfo` (`vulkan-utils` on Ubuntu or `vulkan-tools` on Arch is needed). If you don't know if the game uses DXVK, provide the output anyway.
## Debugging output for a game

Logs can be found through the menubar > Game > View last game's log.

For Wine and Wine Steam you need to enable this manually:

- Right-click game > Configure > Runner options > Output debugging info > Enabled.

Then, run the game you're having trouble with to regenerate the log with updated level of debugging information.