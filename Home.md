![](https://cloud.githubusercontent.com/assets/5377332/9556331/dd4d0f70-4dcb-11e5-96e0-7070b741f560.png)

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
