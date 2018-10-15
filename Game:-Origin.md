# Origin

[Origin](https://www.origin.com) is an online gaming, digital distribution and digital rights management platform developed by Electronic Arts that allows users to purchase games for PC and mobile platforms.

The following is a list of issues and workarounds found when using it under Wine.

## Issues with Origin:

### Updates:

We provide [this handy script](https://raw.githubusercontent.com/DrDoctor13/wine-origin-updater/master/updateorigin.sh) with all of our Origin installers. This is to be used *only when an Origin update is required*. To use it open a terminal and do: `./updateorigin.sh`

Thanks to DrDoctor13/WhatTheBuck for creating this! More detailed instructions can be found by [following this link.](https://github.com/DrDoctor13/wine-origin-updater#wine-origin-updater) 

### Origin In-Game

Origin's overlay, Origin In-Game, doesn't run well under Wine and because of this we recommend you disable it to avoid any potential issues. If a game requires it for certain features go ahead and enable it but no guarantees!

### Game Installs:

Origin tends to have a tough time installing some things. Here's a list of workarounds:

- If your download stops at "Playable":

  - Open the progress view and press the <a href="https://i.imgur.com/8Vv0bva.png">play icon</a> until it resumes downloading.

- VCrun errors out:

  - VCRun tends to fail when installing from Origin if the Lutris runtime is disabled. This can be avoided by making sure "Disable Lutris runtime" is unchecked in the game's system options tab <b>before</b> downloading any games that call for it.

- Directx fails to install when finalizing a download: 

  - Open `/drive_c/Program Files (x86)/Origin Games/Game Name/__Installer/directx/redist` and remove all the `.cab` files.
  - Only these three files should remain: `dsetup32.dll` `DSETUP.dll` and `DXSETUP.exe`
  - Proceed with the installation.

- .NET fails to download (using FIFA 19 as an example):

  - Copy `vc_redist.x64.exe` found in `drive_c/Program Files (x86)/Origin Games/FIFA 19/__Installer/vc/vc2015/redist`
  - Place `vc_redist.x64.exe` into the dotnet redist folder `__Installer/dotnet/dotnet4client/redist`
  - Rename `dotNetFx40_Client_x86_x64.exe` to `dotNetFx40_Client_x86_x64.exe.bak` and rename `vc_redist.x64.exe` to `dotNetFx40_Client_x86_x64.exe`
  - Continue with your install