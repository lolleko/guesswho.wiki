### Client

If you are just interested in playing the gamemode, I suggest you subscribe to the addon on the [Steam Workshop page](http://steamcommunity.com/sharedfiles/filedetails/?id=480998235) or search for servers in the ingame server browser.

### Server:
In order to run a server and customize models taunts etc. You will need to download the source. Follow the steps below:

* Grab the [.zip](https://github.com/lolleko/guesswho/archive/master.zip) here from Github (You can also extract the .gma in your addons folder and delete it afterwards if you prefer teh workshop)
* Extract it to your addons folder e.g:
`<SteamDirectory>/SteamApps/common/GarrysMod/garrysmod/addons/`

* For some reason the navmeshes will not be mounted so you will need to copy them to your maps directory
`addons/guess_who/maps/* -> GarrysMod/garrysmod/maps/`

* The configuration file is located in `addons/gamemodes/guesswho/gamemode/` and called `sh_config.lua`.

Continue reading [Customization](https://github.com/lolleko/guesswho/wiki/Configuration-&-Customization)