### Custom Models (version 2.0 and higher)

Press F1 and use the gui to edit your config. (Only works if you are a server admin)
You can also edit the config by editing `garrysmod/data/guesswho/config.txt`

### Custom Team Colors

You can edit the team colors by changing the RGB values of `GM.TeamSeekingColor` & `GM.TeamHidingColor`. This will affect various elements of the HUD and the scoreboard.

`GM.TeamHidingColor = Color( red, green, blue )`

### Custom NPC and player colors

You can edit the colors that are used for the NPC and player clothing by changing the list `GM.WalkerColors`. You can remove add or edit the colors.


### Custom Taunts

To add a custom taunt sound just copy your sound file into `addons/guess_who/sound/gwtaunts/`.
The sound file currently needs to be in the MP3 format and should be lowercase only and without any spaces.

## WARNING THE FOLLOWING PART IS FOR OLDER VERSIONS ONLY

### Custom Models (versions before 2.0)

You can add custom NPC-/Playermodels to the gamemode.
It is important that you only use regular playermodels, NPC models will **NOT** work!

You can find more player models on the Steam Workshop for Garry’s Mod.

In order to add the new model to the gamemode you will have to find out it’s path. I usually do that by selecting the playermodel from the addon and then use the ´listmodels´ command in the console to print all active models. Since you just recently used it, it should be somewhere at the bottom of that list.

The path should look somewhat like this: `models/player/example/custommodel.mdl`

After that head over to `addons/guess_who/gamemodes/guesswho/gamemode/sh_config.lua` Then open the file with your favorite text editor and search for the list/table `GM.Models`. Append your model path to that list, wrap it in quotation marks and separate multiple entries with a comma.

If you want to you can also disable default models by adding `--` at the beginning of the line or by deleting the path of the model you want to remove completely.

```Lua
GM.Models = {
    ...
    --Citizens
    "models/player/Group01/Male_08.mdl",
    "models/player/Group01/Female_03.mdl",
    --You can add your models to the table
    "path/to/your/model1.mdl",
    "models/player/example/examplemodel2.mdl",
    ...
}
```


Load up the gamemode and see if your model is spawning.

Continue reading [Credits](https://github.com/lolleko/guesswho/wiki/Credits)