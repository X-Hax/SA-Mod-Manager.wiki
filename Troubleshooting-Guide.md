This guide is meant to help you getting SA Mod Manager to work. It addresses some of the common problems and errors.

## Common errors
### "The mods and codes don't show up!"

![](https://i.imgur.com/v5Fy4jv.png)

This means you haven't selected the Game's location, unlike the previous Mod Manager, this Manager can work anywhere and with multiple games, so you have to set the game path manually.

![](https://i.imgur.com/ObkHUoA.png)

Note that if you had the previous Mod Manager before, you can directly update from it to install the new one and it will automatically set the game path for you in that scenario.


### "When I set SADX location, it says, it's the Steam Version! Help!"

![image](https://github.com/X-Hax/SA-Mod-Manager/assets/50106301/dbaf00f8-14ae-445b-b7c3-573690ad41d0)

SADX has multiple PC versions and only the 2004 version is modded (and always will). You can download and install [SADX Mod Installer](https://sadxmodinstaller.unreliable.network/) to convert your game to 2004, note that this will also install the old Mod Manager (for now), you can update to the new one from it directly.

### "The game crashes when I click on Save And Play"

- Go to "Manager Config" tab then click on "Uninstall Mod Loader" and re click on "Install Mod Loader" after. This will re download and install the latest version, this is usually enough to fix most common crashes. 
- If you're still having issues, check if your game start without mods and codes (you can use the Profile feature in the Manager Config tab to save your mods list.)
- Additionally, check your Graphics settings, if you are trying to run at higher resolution than your native one, it won't work in fullscreen mode. 
- If after all the steps above you're still experimenting issues, you can open [an issue here](https://github.com/X-Hax/SA-Mod-Manager/issues/new/choose) or on the [X-Hax Discord Server](https://discord.gg/gqJCF47) through the Troubleshooting section.

### "AppLauncher shows "Unable to detect SADX Mod Loader"
- You have an outdated version of AppLauncher, go to your SADX Folder and delete AppLauncher (the exe and the folder) then open SAModManager and click on "Game Config" -> "Input" and click on "Get AppLauncher". It will download the latest version.