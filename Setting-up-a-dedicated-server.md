# Downloading SteamCMD
(For more information and platforms other than Windows, see the [Valve Developer Community wiki](https://developer.valvesoftware.com/wiki/SteamCMD))

1. Download [SteamCMD](https://steamcdn-a.akamaihd.net/client/installer/steamcmd.zip) (Link also mentioned on the wiki above)

2. Extract to a folder where you would want to host the server

3. Create a script file to run specific commands with SteamCMD, eg. name it `tf2server.txt`
```
@ShutdownOnFailedCommand 1
@NoPromptForPassword 1
force_install_dir ../tfserver
login anonymous 
app_update 232250 validate
quit
```

4. Create a shortcut to SteamCMD (right-click `steamcmd.exe` and `Create shortcut`)

![image](https://github.com/artvin01/TF2-Zombie-Riot/assets/15969488/3e387326-eaf1-4299-a6b8-74ef8ff3a321)

5. Add `+runscript tf2server.txt` to the target of your shortcut in it's properties to run the script

![image](https://github.com/artvin01/TF2-Zombie-Riot/assets/15969488/f31b31af-d84c-4869-8730-1fdfeefce822)

6. Run this shortcut to start installing files, run this shortcut again when you need to update your server too

7. After downloading the TF2 server, go to the directory where `scrds.exe` is located (usually the folder `Team Fortress 2 Dedicated Server`)

8. Create a script file to run specific parameters when starting the server, eg. name it `start.bat`
```
srcds.exe -console -game tf +sv_pure 0 +map zr_evil_pumpkin_farm_v16
```

9. Run your script file to start the server

# Installing Metamod:Source
(For more information, see the [AlliedModders Wiki](https://wiki.alliedmods.net/Installing_Metamod:Source)

1. Download [Metamod:Source](https://www.metamodsource.net/downloads.php/?branch=1.12-dev) (As of this writing, version 1.12 or newer, but not 2.0)
2. Extract it to your server in your `tf` folder (lines up to be tf/addons/metamod/)

# Installing SourceMod
(For more information, see the [AlliedModders Wiki](https://wiki.alliedmods.net/Installing_SourceMod)

1. Download [SourceMod](https://www.sourcemod.net/downloads.php?branch=dev) (As of this writing, version [1.13.7299](https://sm.alliedmods.net/smdrop/1.13/sourcemod-1.13.0-git7299-windows.zip) is a must)
2. Extract it to your server in your `tf` folder (lines up to be tf/addons/sourcemod/)

# Installing Dependencies

.smx files should belong in your addons/sourcemod/plugins folder
You can safely ignore .sp and .inc as those are for scripting

1. Download [TF2Attributes](https://github.com/FlaminSarge/tf2attributes/releases) (.smx to plugins, .txt to gamedata)
2. Download [SM-TFEconData](https://github.com/nosoop/SM-TFEconData) (.smx to plugins, .txt to gamedata)
3. Download [SM-TFUtils](https://github.com/nosoop/SM-TFUtils/releases) (.smx to plugins, .txt to gamedata)
4. Download [File Network](https://github.com/Batfoxkid/File-Network/releases) (.smx to plugins, .txt to gamedata)
5. Download [Timescale Windows Fix](https://forums.alliedmods.net/showthread.php?t=324264) (.smx to plugins, .txt to gamedata)
6. Download [TF2Items](https://builds.limetech.io/?project=tf2items) (.dll to extensions, .txt to gamedata)
7. Download [CollisionHook](https://github.com/voided/CollisionHook/releases) (.tf2.dll to extensions, .txt to gamedata)
8. Download [CBaseNPC](https://github.com/TF2-DMB/CBaseNPC/releases) (.dll to extensions, .txt to gamedata)
9. Download [SMExt-SourceScramble](https://github.com/nosoop/SMExt-SourceScramble/releases) (.dll to extensions)
10. Download [Edit Limiter](https://raw.githubusercontent.com/sapphonie/tf2-edict-limiter/main/gamedata/edict_limiter.txt) (.txt to gamedata)
11. Download [LoadSoundScript](https://github.com/haxtonsale/LoadSoundScript) (.dll to extension) 
12. Download [vscript-ext](https://github.com/Mikusch/vscript-ext) (.dll to extension)
13. (If you want to compile the project by yourself) Download [MoreColors](https://github.com/DoctorMcKay/sourcemod-plugins/blob/master/scripting/include/morecolors.inc) (.inc to scripting/include)

# Installing TF2: Zombie Riot

1. Download the [contents of the GitHub](https://github.com/artvin01/TF2-Zombie-Riot/archive/refs/heads/master.zip)

2. Install them where they would go (models to tf/models, gamedata to tf/addons/sourcemod/gamedata, etc.)

3. Download the [Compiled Plugin](https://github.com/artvin01/TF2-Zombie-Riot/actions/workflows/compile_zr.yml) (the .smx chosen below, if you do not see it, click on "build" first and you may need to log in into GitHub)

![image](https://github.com/artvin01/TF2-Zombie-Riot/assets/15969488/f460adce-f34c-441a-89e8-c4cca053503e)
![image](https://github.com/artvin01/TF2-Zombie-Riot/assets/15969488/8bea7dd2-f276-40e5-b4c1-3e1ae7ca47c6)

4. Add entries to your `addons/sourcemod/configs/database.cfg`
```
"zr_local"
{
	"driver"			"sqlite"
	"database"			"zr_local_database"
}
"zr_global"
{
	"driver"			"sqlite"
	"database"			"zr_global_database"
}
```

# Troubleshooting

Q. I am having trouble installing and using SteamCMD  
A. See the [Valve Developer Community wiki](https://developer.valvesoftware.com/wiki/SteamCMD) for insight.

Q. My TF2 server console is blank  
A. Use the script file, `-console` is needed.

Q. MetaMod:Source is not loading  
A. See console for errors, use the command `meta` to check if it's running.

Q. SourceMod is not loading  
A. See console for errors, use the command `sm` to check if it's running.

Q. One of the dependencies is not loading  
A. See console for errors, check the plugin on it's error.

Q. Zombie Riot is not loading  
A. See console for errors, check the plugin on it's error.

Q. Models and sounds are errors  
A. Make sure sv_pure on your server is set to 0, restart your **client** and server afterwards.

Q. Zombies aren't moving  
A. Make sure the map has a nav mesh (.nav for the map), generate one using nav_generate.