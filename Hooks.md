## All hooks are run serverside

See https://github.com/lolleko/guesswho/blob/master/gamemodes/guesswho/gamemode/round.lua for detailed information.

### GWPreGame
called when the pregame phase starts ( after post round ) 

### GWCreating
called when the npc creation phase begins ( after pre game )

### GWHide
called when the hiding phase begins ( after creation )

### GWSeek
called when the seeking phase begins ( after hiding phase )

### GWOnRoundEnd( caught )
Due to a bug this hook will rarely be called twice after a round use with caution at them moment.
called immediately after a round ends.

caught = true hiders found ( seekers win );
caught = false hiders not found ( hiders win )

### GWPostRound
called when the post round phase begins ( after seeking phase )