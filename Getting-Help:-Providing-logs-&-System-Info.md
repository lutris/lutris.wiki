# What we need to help you (TLDR):
1. Brief description of your problem
2. `lutris -d` output. Close Lutris, run `lutris -d` in the terminal. Reproduce your problem, then share the output.
3. Click the Configure button > Runner options > Output debugging info > Enabled and launch your game. Output log can be found by clicking the log button on the right sidebar.
4. Your distribution, version, type of desktop environment.
5. Optionally, a screenshot of the issue.

Send it via https://paste.ubuntu.com or a similar service.

# Providing info

We cannot help you if you don't provide logs or your system info. Things like distro version, desktop environment, window manager, and graphics card/driver help us narrow down the issue you're having.

We can't guess your problems from vague descriptions and/or screenshots alone. Adding a screenshot is fine, and sometimes helps to diagnose the problem, but that is usually only if we have seen the problem before.

When you're done gathering the information upload it to https://paste.ubuntu.com and post your link along with your issue to [our Discord server](https://discord.gg/Pnt5CuY) or the [Lutris forums](https://forums.lutris.net/).

## Lutris debugging output

To get output of a game installation start Lutris through the terminal with `lutris -d`. The terminal will contain information about the installation.

## Graphics information

Graphics information is included in `lutris -d` output starting from Lutris 0.5.0.

## Debugging output for a game

For Wine and Wine Steam you need to enable log output manually:

- Click the Configure button on the right sidebar > Runner options > Output debugging info > Enabled.

Run the game you're having trouble with to regenerate the log to update the level of debugging information.

Logs can be found by clicking the logs button on the right sidebar:

![](https://i.imgur.com/FgLtkPx.png)
![](https://i.imgur.com/ivheBmT.png)
