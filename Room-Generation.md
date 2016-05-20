# Introduction
One of the most important concepts of procedural level generation in a roguelike styled game is, obviously, the rooms themselves. There are many kinds of generation methods that are possible when building a room, and so this page explains the organization process planned for room generation throughout the game. Strong room generation can help determine the game flow, mechanics, and general playstyle of a game session, and as developers we must strive to achieve that experience.

# Implementation
In order to create randomly procedurally generated 2D terrains, we utilized the principles of **cellular automata**. Our application of cellular automata would be best described in an example--take, for instance, a 10x10 2D grid that we want to populate with crossable and un-crossable terrain. 

Randomly populating the 10x10 grid without any discretion as to how the the terrain is generated would make a chaotic mess which the player could not navigate; this is where cellular automata can save the day! Instead of purely randomizing the playable terrain and calling it a day, we must recursively check every 3x3 grid *within* the 10x10 grid to see if at least five of the nine grid spots are populated by un-crossable terrain AFTER randomly populating about 40% of the 10x10 grid with un-crossable terrain. 

Every 3x3 grid which is not populated by at least 5 un-crossable terrain spots are instead changed to be crossable. Filling the 3x3 grid whose majority of spots are un-crossable and cleaning out the minority 3x3 grids of un-crossable terrain results in a randomly generated map that is both random *and* playable. This process can be recursively called as many times as necessary to increase the effect. This convoluted explanation is best shown with an image of the effect, as shown in [this](http://www.roguebasin.com/index.php?title=Cellular_Automata_Method_for_Generating_Random_Cave-Like_Levels) link.

# Initial Ideas

## Corridors
Because the game is mainly hosted on a school setting, our randomization for room generation can behave like that of a school. An indoors school is often a wide set of floors containing classrooms connected by hallway corridors. Using this as a base-line, we can incorporate that for our game project as well.

## Corridors
Simulating school hallways, the random structure for this kind of map is only intended as a vessel for player movement between rooms. While there can be obstacles in the way against the player, the real chaos doesn't begin until the player enters a room. In this kind of situation, the corridors generate with these goals in mind:
* Generate a linear or elongated route passage that travels through most of the map on an x-y scale. A diagonal path, for example, would fulfill this condition easily.
* Some cells in this route will be assigned an entry point to reach a room. The doors follow a set of rules as well, where no two doors can be adjacent to each other by a set number of spaces, or how many rooms are needed for this particular hallway floor.

When a room has been assigned to a corridor, a generation rule is given to it. The following section will explain about rooms specifically.

### Rooms
Rooms are the most important portion of the game. A room acts like a traditional roguelike chamber or level, but the way it may generate its randomness may be controlled. A room must first be given generation rules before it begins creating the content inside it. Generation rules can differ greatly based on the intention of what the room should be. The following points are examples of generation rules for a room:
* Generate a typical dungeon room connected to a series of additional challenge rooms. These passages simply challenge the player with enemies, the occasional minor item upgrade, or things like that.
* Generate a treasure room. Such a bonus can be a different spellbook the player can use, or equipment that the player can equip to improve their survivability.
* Generate a trap room. Good luck! For instance, more enemies could be created here to cause some chaos.
* Generate an exit room. These rooms contain passages to reach the next floor of the hallway corridor, allowing the player to progress through the game.

When generating a room, there are two types of layering to keep in mind: the background and the sprites.
* Generation of the background can vary greatly. Should the room be generated like a maze-corridor (i.e. a hallway?)? Should there be more linear and square-based walls, like a manmade structure? Should it be more natural like a cavelike setting?
* Generation of the sprites focus more on the difficulty of the room. How many enemies do we want? Do we want rewards?

## Putting It Together
When a level is made, we begin with the generation of the hallway. Based on the current game progression, certain quotas or rules must be met when generating the hallway. Every hallway has a required set of starting rooms that need to be generated -- at minimum, one of those starting rooms must lead to an exit eventually. After that, the amount of treasure, trap, or difficult rooms varies depending on game progression and difficulty factors.

# Final Execution

The room generation, while initial ideas certainly spanned an ambitious goal, still has the same spirit within it. That is, the idea is still based on different rulesets to create different types of rooms.

The RoomManager is a master class that helps manage actually generating the map and its tile graphics. However, in order to generate a map of walls and floors, we'll need a ruleset. Enter the base ruleset. This class acts as an abstract interface for actual rulesets to be based off from, so for the room manager, it just sees some ambiguous ruleset and performs that. That's the beauty of polymorphism.

The procedure goes:
* Generate the tile map of walls and floors.
* Convert those collision flags into graphical tiles using the Autotiling algorithm and the selected Tileset (another abstract entity).
* Finally, assign enemy, player, and exit spawn points based off of flood fill.

# Flood Fill
The flood fill algorithm is a traditional flood fill as per [Wikipedia's official page on Flood Fill.](https://en.wikipedia.org/wiki/Flood_fill) It is used to help verify that a player spawn can actually reach to the corresponding exit point among other conditions. That way, the game is not impossible to complete.


Initial tests are on a flood filled scene, tileset, and derived room manager to help diagnose any problems that flood fill may have encountered. The results indicate as shown of which areas were flooded from the player start point.

![Cellular Automata Flood Fill](http://puu.sh/oNFnI/a2fd96b010.jpg)

![Pure Random Flood Fill](http://puu.sh/oNFpd/1d50ceab94.jpg)

![The Nazareth ruleset helped figure out errors quickly.](http://puu.sh/oNFwx/ed1eb336bb.jpg)

Overall, flood fill's algorithm was actually successful! However, an initial bug report found that it kept reporting false positives, especially for cramped maps. This led to defaulting to an impossible space, making the room unsolvable. This actually happened because the code initially did not consider multiple flood fill runs to go. A boolean clearable was used to help mark a map as successfully filled. But the map's mark variables themselves are not sweeped clear after additional runs. This got incredibly obvious once Debug messages proved this to be true. Thus a fix was made and there was improvement in the general Tile verification libraries.

In the future, it is possible to help invoke LCP and make the clearable actually a return input from the void input of floodFill. This will make the code far more readable and less reliant on the map verification function.