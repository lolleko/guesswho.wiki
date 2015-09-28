### Custom Models

You can add custom NPC-/Playermodels to the gamemode.
It is important that you only use NPC models not regular playermodels they will **NOT** work!

You can find more NPC models on the Steam Workshop for Garry’s Mod. Although often playermodels include a NPC model (often labeled as playermodel/npc) you first should make sure that one exists by going into singleplayer and opening the NPC tab in the spawn menu.

In order to add the new model to the gamemode you will have to find out it’s path. I usually do that by spawning the NPC from the addon and then use the ´listmodels´ command in the console to print all active models. Since you just recently spawned it it should be somewhere at the bottom of that list.

The path should look somewhat like this: `models/example/custommodel.mdl`

After that head over to `addons/guess_who/gamemodes/guesswho/gamemode/sh_config.lua` Then open the file with your favourite text editor and search for the list/table `GM.Models`. Append your model path to that list, wrap it in quotation marks and separate multiple entries with a comma.

If you want to you can also disable default models by adding `--` at the beginning of the line or by deleting the path of the model you want to remove completely.

>…

>"models/Humans/Group02/female_03.mdl",

>--You can add your custom models here:

>“path/to/your/model1.mdl”,

>“models/example/examplemodel2.mdl”,


Load up the gamemode and see if your model is spawning or open the F1 Menu, go to taunts select your model from the dropdown and check if it’s displaying correctly. 


### Custom Team Colors

You can edit the team colors by changing the RGB values of `GM.TeamSeekingColor` & `GM.TeamHidingColor`. This will affect various elements of the HUD and the scoreboard.

`GM.TeamHidingColor = Color( red, green, blue )`


### Custom Taunts

To add a custom taunt sound just copy your sound file into `addons/guess_who/sound/gwtaunts/`.

**NOTE:** this file currently needs to be in the mp3 format I will add wav support at some point.

To add custom body taunts/sequences you can append the sequence name to the list `GM.ValidSequences` make sure the sequence is supported by at least a model.

If you don’t know what a sequence is or how to find new ones you better leave this list untouched.

Continue reading [Credits](https://github.com/lolleko/guesswho/wiki/Credits)