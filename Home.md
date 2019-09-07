Welcome :)

Any code documentation is going to be in here.

My focus from the onset was to develop the appropriate automation features crucial for the game to run, without hindering the player’s experience. This included:
* A proper level builder to construct the environment (by respecting a set of criterias fed beforehand) on mission start.
* An autonomous selection manager script to centralise selection and movement order requests of a player’s unit.
* Custom pathfinding scripting (because the level was to be constructed tile by tile, pre-baking and using in-built navmesh was not practical).
* Preloaded/pre-instantiated pools of units to draw from when spawning them (or store back when they get “killed” in-game), hence avoiding calling the “instantiate/destroy” functions too much at runtime.
* Making the minimap provided by Luke clickable/interactive to allow for fast camera travel throughout the level.
* Integrating the artwork and resolving conflicts in the master build.
* Implementing the mine + resource gathering + objective/victory/defeat logic (WIP).
* Possibility to load a custom player-made level from the main menu (WIP).

![DataMiners poster01](https://i.imgur.com/ON8uIbN.png)
