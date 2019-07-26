# Overwatch on Linux (Wine)

**_Note: The game won't work correctly if it was installed on an NTFS or BTRFS partition. Please choose an Ext4 drive as destination instead._**

### Wine dependencies
Wine dependencies are **required** for Overwatch to work. Please follow the instructions on [Wine Dependencies](https://github.com/lutris/lutris/wiki/Wine-Dependencies) page to get them.

### DXVK dependencies
As the installer uses DXVK by default, please follow the instructions on this page: [How to: DXVK](https://github.com/lutris/lutris/wiki/How-to:-DXVK).<br>
Otherwise, the game **will not work**.

## Battle.Net
Blizzard Battle.Net will be installed when you run the Lutris Installer for Overwatch.<br> To make it work properly, make sure you follow to instructions on: [Blizzard App](https://github.com/lutris/lutris/wiki/Game:-Blizzard-App) page before attempting to install Overwatch.

## Known issues

### Game issues

- Sometimes, the game will not detect your native resolution properly and fallback to something much lower, resulting in a blurry image and incorrect cursor position. To fix that, use arrows keys/spacebar/enter to access settings menu and change to your real resolution.

- On the first launch with DXVK version, the game may stutter A LOT and have way worse FPS. This is only temporary and is a result of DXVK building shader cache in advance (using Lutris-provided state cache file). Be patient and the performance will be back to normal.

- The stuttering may persist/reappear if you play with settings higher than Low or there was a release of new content. Just spectate your friends/play a bit and it will disappear.

- Highlights won't save (results in error). To workaround that, switch the format to WebM, as the issue is MP4 specific.

- If starting from Blizzard App crashes the game/you only see a black screen for quite a while now, you need to disable Streaming feature in Blizzard App

- If you find the game runs slow, set everything to LOW/OFF and set Render Scale to 100% or lower.

- Certain keys may not save when bound in the settings menu. One workaround is to change the keybindings from outside of the game. For example, if you can't assign Left Control to crouch, try assigning Right Control in-game, and then temporarily swapping them by running:
`xmodmap -e "keycode 37 = Control_R"`
`xmodmap -e "keycode 105 = Control_L"`

- Some people have issues with the mouse/camera moving by itself or stuck looking up/down and spinning. First, try going to the in-game menu (Escape). If this doesn't fix it, make sure  the window size matches the game's aspect ratio. You can solve this by resizing the window manually. For example, a 16:9 user can run the game in windowed mode via 
`wmctrl -r Overwatch -e 0,180,140,1792,1008`
Changes to your mouse sensitivity via xset can also cause issues, so make sure to reset everything to default when troubleshooting

- The game may start in a much smaller window than the resolution the game is set to. To quickly make it display at full resolution, press Alt+Enter 2 times.
<br>To permanently fix that, either enable **Borderless Windowed** mode, or keep it in Fullscreen and simply add<br>
`WindowedHeight = "1080"`
`WindowedWidth = "1920"`<br>
lines under `[Render.13]` in the configuration file located in <br>`~Games/overwatch/drive_c/users/USERNAME/My Documents/Overwatch/Settings/`<br>This may also help with mouse issues mentioned above. Example:

  ![](https://i.imgur.com/wcz8YuA.png?1)

- There are problems with ultrawide support (21:9 aspect ratio) in [Wine/Overwatch] when using standard (non-lutris) Wine builds (https://bugs.winehq.org/show_bug.cgi?id=42675#c11) and a workaround is required. Use wmctrl as shown here:

  ![](https://i.imgur.com/7985pXP.png)

### GPU specific issues

- Intel iGPUs fail to launch Overwatch. To fix this you need to edit `Settings_v0.ini` manually. Open Lutris from a terminal `lutris` and grab your GPU vendor/device id. Using an i7-7500U as an example:

```
INFO     2019-02-19 18:43:38,415 [startup.check_driver:54]:Running Mesa driver 18.0.5 on Mesa DRI Intel(R) HD Graphics 620 (Kaby Lake GT2)  (0x5916)
INFO     2019-02-19 18:43:38,415 [startup.check_driver:64]:GPU: 8086:5916 17AA:224F using i915 drivers
```

The vendor id being `8086` and `5916` being the device id. Convert from hex into decimal:

```
echo $((0x8086)) $((0x5916))
32902 22806
```

Open `drive_c/users/$USER/My Documents/Overwatch/Settings/Settings_v0.ini` and add:

```
[GPU.6]
GPUDeviceID = "22806"
GPUName = "Intel(R) HD Graphics 620"
GPUScaler = "70.000000"
GPUVenderID = "32902"
```

- On Vega cards, the hair on characters may appear broken. [Example](https://i.imgur.com/RmWCuCs.jpg). This is caused by an issue in LLVM 7.0. Simply update to `mesa-git` and LLVM 8.0.

- To reduce input lag on Nvidia cards add vblank_mode=0 to System options. With `vblank_mode` being the key and `0` the value.