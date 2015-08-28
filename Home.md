![](https://cloud.githubusercontent.com/assets/5377332/9556331/dd4d0f70-4dcb-11e5-96e0-7070b741f560.png)

## Create a new app file for RocketLaunch
### ## aarcade\apps\RocketLaunchMame.app

    "app"
    {
	    "name"		"RocketLaunchMame"
	    "executable"		"I:\RocketLauncher\RocketLauncher.exe"
	"filetypes"
	{
		"zip"
	}
	"filespaths"
	{
		"path0"
		{
			"path"		"I:\Roms\Arcade Roms\Mame Stripped\"
			"type"		"mame"
			"extensions"
			{
				"zip"		"zip"
			}
		}
	}
	"screenspath"		"I:\RocketLauncher\Media\Mame Artwork\snap\"
	"marqueespath"		"I:\RocketLauncher\Media\Mame Artwork\marquee\"
	"commands"		"-s MAME -r $QUOTE$SHORTFILE$QUOTE"
	"logourl"		""
	"acquireurl"		""
	"title"		"RocketLaunch MAME"
	"description"		"Lancher for frontends"
	"disabled"		"0"
    }

    Set the rom path and an extension. (This is just so AArcade doesn't complain about missing file as you can't supply RL with just the romname.

    Set the Item type. Just use MAME here and then your items get created "aarcade\library\MAME". You can also see you will have MAME inside of AArcade to be filtered.

Set the .app name (RocketLaunchMame) from the above example:"" "name" "RocketLaunchMame" """

Set a default model to be used for a game when you spawn a cab. Just type the path to it. models/cabinets/two_player_arcade.mdl

Set the Screens and Marquees directory. This will create a full path hardlink to the image.

Now generate items for hyperspin and you will find your items in the library under MAME.

After they generate load up AA and middle click to spawn as usual. Filter the list on the top right by selecting MAME. All of your items should be here and when you add you should see all artwork and will be launchable with RL.


------------------------------------------------------------------
### Building from a rom folder

Self explanatory here. You only set Rom path, Item Type, App (emu profile), default model and optional directory's.

