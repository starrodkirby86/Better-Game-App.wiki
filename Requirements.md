# Player Functional Requirements

## Start Screen

* The user shall be able to select **Begin Journey** to launch the game.
* The user shall be able to type **ALT-F4** or click the exit button to exit the game.

## Game Scene

* The user shall be able to use the **arrow keys** to move the player up, down, left, or right.
* The user shall be able to type **CTRL** or press **left mouse-click** to attack enemies.
* The user shall be able to advance to the next generated map if they make contact with the staircase sprite.
* The user shall be transferred to the start screen again if their character dies.

## Game Over Scene

* The user shall be able to type **ALT-F4** or click the exit button to exit the game.

# Program Functional Requirements

* The game application shall have randomly procedurally generated game play elements.
* The game application shall have functions that handle constant game updates for turn-based game play.
* The game application shall have functional artificial intelligence elements for enemy behaviors.

# Non-Functional Requirements

## Size

The game application shall not exceed 1024 MB of memory usage.

## Reliability

The game application must be reliable at all times. The application's fail-safes (flood-fill to check if level has a reachable staircase exit) shall catch errors 99.99% of the time. The application shall be running as expected 99.99% of the time.

## Speed

The game application shall load new generated maps within <100ms.

## Ease of Use

The game application should be fully usable by an inexperienced user with 5 minutes.

## Portability

The game application shall be playable on recent versions (2010 or later) of Windows, Mac OS X, and Linux.