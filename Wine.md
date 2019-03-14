While Lutris provides and uses its own Wine builds to run Windows games, it's still required to install all Wine dependencies on your system to ensure a working experience. The easiest way to get them is to install Wine system-wide through your package manager. The version of Wine installed should not matter, it is not even required for wine to be present as long as all dependencies are satisfied, although Lutris will display a warning message if it cannot detect an existing installation of Wine.

## Distribution-specific instructions

###  Arch/Antergos/Manjaro/Other Arch derivatives
First, [enable multilib](https://wiki.archlinux.org/index.php/official_repositories#Enabling_multilib). Then, execute following command:
> sudo pacman -Sy wine-staging giflib lib32-giflib libpng lib32-libpng libldap lib32-libldap gnutls lib32-gnutls mpg123 lib32-mpg123 openal lib32-openal v4l-utils lib32-v4l-utils libpulse lib32-libpulse libgpg-error lib32-libgpg-error alsa-plugins lib32-alsa-plugins alsa-lib lib32-alsa-lib libjpeg-turbo lib32-libjpeg-turbo sqlite lib32-sqlite libxcomposite lib32-libxcomposite libxinerama lib32-libxinerama ncurses lib32-ncurses opencl-icd-loader lib32-opencl-icd-loader libxslt lib32-libxslt libva lib32-libva gtk3 lib32-gtk3 gst-plugins-base-libs lib32-gst-plugins-base-libs vulkan-icd-loader lib32-vulkan-icd-loader cups samba


***

### Ubuntu/Linux Mint/Other Ubuntu derivatives
First, enable 32 bit architecture:
```
sudo dpkg --add-architecture i386 
```
Download and add the repository key:
```
wget -nc https://dl.winehq.org/wine-builds/winehq.key
sudo apt-key add winehq.key
```

Add the repository:

For different versions, use different commands:

`Ubuntu 18.10:`
```
sudo apt-add-repository 'deb https://dl.winehq.org/wine-builds/ubuntu/ cosmic main'
```
`Ubuntu 18.04 / Linux Mint 19.x:`
```
sudo apt-add-repository 'deb https://dl.winehq.org/wine-builds/ubuntu/ bionic main'
```
_Note: if you use older versions of Ubuntu / Linux Mint, then please upgrade._


Update packages:

```
sudo apt update
```
Now, install **Wine Staging**:
```
sudo apt install --install-recommends winehq-staging
```

If you get `The following packages have unmet dependencies` error, execute following command instead:
```
sudo apt install --install-recommends winehq-staging wine-staging wine-staging-i386
```

Install these libraries too for compatibility with some special applications (Battle.Net, Origin, etc):
```
sudo apt install libgnutls30:i386 libldap-2.4-2:i386 libgpg-error0:i386 libxml2:i386 libasound2-plugins:i386 libsdl2-2.0-0:i386 libfreetype6:i386 libdbus-1-3:i386 libsqlite3-0:i386
```
Now all Wine applications should work just fine (hopefully).
***

### Solus
Execute following command:
```
sudo eopkg install wine wine-devel wine-32bit-devel winetricks
```

***

### Other distributions
To get Wine on other distributions, consult with [WineHQ Download](https://wiki.winehq.org/Download) page.