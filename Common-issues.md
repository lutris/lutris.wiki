This sidebar is **Work in progress**..

This section is dedicated for users to share their problems and solution with lutris.

## INFO

1. **Follow the template:**

`## <SUMMARY_OF_AN_ISSUE>`<br />
`<INFO_ABOUT_THE_ISSUE>`<br />

`**PROBLEM:**`<br />
`<PROBLEM_DESCRIPTION>`<br />

`**SOLUTION:**`<br />
`<SOLUTION_DESCRIPTION>`<br />

2. **Do not babysit the end-user**<br />
Provide the info as effective as possible.

### wine: cannot find winemenubuilder.exe

wine's using winemenubuilder.exe to transfer windows shortcuts to linux application menu. This option is not recommended to use with Lutris since lutris has it's own way of dealing with shortcuts. Using winemenubuilder might cause semi-functioning or invalid shortcuts.

**ERROR:**<br />
`wine: cannot find L"C:\\windows\\system32\\winemenubuilder.exe"`

**SOLUTION:**<br />
It's possible to add `DLL override` with Key `winemenubuilder.exe` and value `d` to disable or `b` to enable.
