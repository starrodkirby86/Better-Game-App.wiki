## Planned/Potential Features

Please bear in mind that this list is very much **tentative**, and as such, it would be unwise to assume that all of these ideas will be realized in production.

* Two-dimensional, top-down (bird's eye perspective) visual style
* Turn-based game play elements
* Randomly procedurally generated game elements, including game play terrain, enemy battle statistics, player equipment
* Gradually increasing difficulty based on random generation
* Finite amount of levels to play
* "Survival" mode wherein there is potentially an infinite amount of game play until player runs out of game resources
* Visual assets and materials that are created in-house

## Player Functional Requirements

## Start Screen

The user shall be able to select **Begin Journey** to launch the game.

The user shall be able to type **ALT-F4** to exit the game.

## Game Scene

The user shall be able to use the **arrow keys** to move the player up, down, left, or right.

The user shall be able to type **CTRL** or press **left mouse-click** to attack enemies.

The user shall be able to advance to the next generated map if they make contact with the staircase sprite.

The user shall be transferred to the start screen again if their character dies.

## Game Over Scene

The user shall be able to exit the game by typing **ALT-F4**.

### Program Functional Requirements

* The game application shall have randomly procedurally generated game play elements.
* The game application shall have functions that handle constant game updates for turn-based game play.
* The game application shall have functional artificial intelligence elements for enemy behaviors.

### Non-Functional Requirements

* The game application shall be playable on Windows 7/8/10.
* The game application shall not exceed 1024 MB of memory usage.
