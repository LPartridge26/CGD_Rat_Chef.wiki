
# The Game manager: 

The Game Manager controls the entire game loop. 

At the start of the game, it sets the rat and chef variables in the round manager and starts the first round.

At the end of a round, the Game Manager checks what round number it is on, grabs the score (not implemented yet) and then starts the second round. 

### Variables that could be useful to know about:
* Max rounds(int)
* Round number(int)
* Scores(int array)


# The Round Manager
When a round is started, the players' positions are reset. A timer counts down, after which the "Round ended" boolean is set to true and is checked by the Game Manager, who then restarts the round.

The Round Manager also holds a reference to the score manager.


### Variables that could be useful to know about:
* Round Length (float)
* Counter (float) -> Basically the time that has passed
* Rat spawn (Actor)
* Chef spawn (Actor)


The Rat Spawn and Chef Spawn are actors in the asset map and can be moved around. At the start of the round, the players' positions will be reset to their corresponding spawn points.



## Function added to Game Mode

Inside the Game Mode, there are now working references to the BP Actors of the player characters. They are called "Rat BP" and "Chef BP"
