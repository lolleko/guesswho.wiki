**NOTE:** In order to fix missing animations e.g no sitting animation for players, either use a clean install of Garry's Mod or disable all add-ons that might modify the player animations.

### Client

If you are just interested in playing the gamemode, I suggest you subscribe to the add-on on the [Steam Workshop page](http://steamcommunity.com/sharedfiles/filedetails/?id=480998235) or search for servers in the in-game server browser.

### Listen Server

If you want just a small server to play with some friends just subscribe to the gamemode and start up a Multiplayer game via the main menu.

### Dedicated Server

In order to run a dedicated server and customize models taunts etc. You will need to download the source. Follow these steps below:

* Grab the [.zip](https://github.com/lolleko/guesswho/archive/master.zip) here from Github. You can also extract the .gma in your addons folder and delete it afterwards if you prefer the workshop. But make sure that if you have downloaded the gamemode from here or extracted the .gma that you delete the .gma file! Do not keep both .gma and the downloaded/extracted folder.

* Extract it to your addons folder e.g:
`<SteamDirectory>/SteamApps/common/GarrysMod/garrysmod/addons/`

* For some reason the navmeshes will not be mounted so you will need to copy them to your maps directory
`addons/guess_who/maps/* -> GarrysMod/garrysmod/maps/`

* The configuration file is located in `addons/guesswho/gamemodes/guesswho/gamemode/` and called `sh_config.lua`.

Continue reading [Customization](https://github.com/lolleko/guesswho/wiki/Configuration-&-Customization)