## Client

If you are just interested in playing the gamemode, I suggest you subscribe to the add-on on the [Steam Workshop page](http://steamcommunity.com/sharedfiles/filedetails/?id=480998235) or search for servers in the in-game server browser.

## Listen Server & Dedicated Server

### 2.0 and higher

**Use the steam workshop just add the game mode to your host workshop collection!**

Continue reading [Customization](https://github.com/lolleko/guesswho/wiki/Configuration-&-Customization)


***

***


### 1.X

If you just want a server without any configuration just start a server via the Main Menu!

In order to run a server and customize models taunts etc. You will need to download the source. Follow these steps below:

* Grab the [.zip](https://github.com/lolleko/guesswho/archive/master.zip) here from Github and unpack it. You can also extract the .gma if you prefer the workshop.

* Move the unpacked/extracted folder to your addons directory e.g:<br>
`<ServerDirectory or SteamDirectory>/GarrysMod/garrysmod/addons/`

* Delete the .gma! Do not keep gma AND the extracted folder.

* For some reason the navmeshes will not be mounted so you will need to copy them to your maps directory<br>
`addons/guess_who/maps/* -> GarrysMod/garrysmod/maps/`

* The configuration file is located in `addons/guesswho/gamemodes/guesswho/gamemode/` and called `sh_config.lua`.

**NOTE:** In order to fix missing animations e.g no sitting animation for players, either use a clean install of Garry's Mod or disable all add-ons that might modify the player animations. Read more here: [Quickfixes](http://steamcommunity.com/workshop/filedetails/discussion/480998235/458604254447682530/)!