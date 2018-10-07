This sidebar is Work in progres..

This section is dedicated for users to share their problems and solution with lutris.

# wine: cannot find winemenubuilder.exe

wine's using winemenubuilder.exe to transfer windows shortcuts to linux application menu. This option is not recommended to use with Lutris since lutris has it's own way of dealing with shortcuts. Using winemenubuilder might cause semi-functioning or invalid shortcuts.

**ERROR:**<br />
`wine: cannot find L"C:\\windows\\system32\\winemenubuilder.exe"`

**SOLUTION:**<br />
It's possible to add `DLL override` in Game Congiguration (GAME > Configure) as:

Key                        Value          
`winemenubuilder.exe`      `d`       To disable winemenubuilder.exe
`winemenubuilder.exe`      `b`       To enable winemenubuilder.exe
