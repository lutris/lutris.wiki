# Performance Tweaks
Some performance tweaks you can do. They give different effects depending on what setup you have. They can have interactions with each other, for example: CSMT + GL_THREADED can work together for increased fps, but sometimes only using 1 or the other is better. The only way to figure this out, is by testing it out for yourself. Installer creators will use good defaults, but if you are obsessed and want more fps, you can tweak.

## Wine
Some tweaks you can do on the Wine side, they are set using "Wine configuration" or "Wine registry".
### Changing Windows version
Sometimes games work different if they see a different Wine version set. Change it with Wine Configuration.

### Vanilla CSMT
Command Stream Multi Threading, the implementation available since Wine 2.6, now standard on since Wine 3.3. Enabled using Wine registry: `[HKEY_CURRENT_USER\Software\Wine\Direct3D] DWORD: "csmt"="0" or "1"`

### Staging CSMT
Command Stream Multi Threading, the implementation in Wine Staging. Enabled using the Staging Tab in Wine configuration. NOTE: You can activate this as default, or per .exe by adding that application in Application tab, then selecting it, and then going to Staging tab.

## NVidia GPU

### __GL_THREADED_OPTIMIZATION

### __GL_SHADER_CACHE

### __GL_YIELD

### triple_buffer + vsync

## AMD GPU

### mesa_glthread
