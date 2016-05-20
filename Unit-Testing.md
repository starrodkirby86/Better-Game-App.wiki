## Preface

Unit testing is an essential part of software development. Ensuring that the final product is stable, reliable, and operates as expected is made possible with unit testing.

## Unity Testing Resources

Unity has [official tools](https://www.assetstore.unity3d.com/en/#!/content/13802) for testing available in the Unity Asset Store. There is also a [tutorial video](https://unity3d.com/learn/tutorials/modules/beginner/live-training-archive/test-tools) available that explains how to properly use the testing tools provided by Unity.

## Goals

First, our group should download and install the Unity Test Tools, then watch the tutorial to learn how to properly use the program.

Next, our group must determine what project elements we must test and to what extent they must be tested.

Finally, our group should document our testing phase and submit our results on this page.

## Initial Discoveries

After downloading, importing, and studying the Unity Unit Testing Tools, I have realized that they have provided a comprehensive variety of testing tools for many scenarios. In particular, there are testing scripts for testing the code itself and tests for the Unity objects whose behavior is determined by our code. 

The code testing tools come in the form of scripts that can be connected to our code: for example, there is a C# script called *BoolComparer* that consists of a pre-written class that checks two values against each other--the user simply has to modify the placeholder values to use the script in their system.

The Unity object testing tools are similar to the code testing tools in that they are C# scripts, but they are instead attached by the user to the context menu for each game object. For example, if the player object has health that is supposed to decrease when they touch an enemy object, there will be an int value associated with the player called *health*. The tester would then find the unit test that checks int values, attach it to the player object, and add *int health* to the unit testing parameter. The console will then output any error logs based on the user's parameters.

The unit testing is all done on a separate branch for a few reasons: the master branch on our GitHub is intended to be for the final product. Unit tests have no place in our final product, because users will be interacting and using our game from our master branch. Unit tests, while necessary for creating a robust, stable program, add unnecessary bloat to the code and slow down the system. A better solution would be to do our testing on a separate branch, then make modifications to our code in master based on our testing results.

## Implementation

### Haskell List Comprehension

Despite our initial discoveries and plans, we found that there is a wide range of possibilities for testing our project. Using multiple languages (Haskell and C#) and diagrams, we were able to cover a broader range of potential test candidates.

Our tiling algorithm requires dozens of cases to make a consistent, visually appealing terrain for our game. Our visual designer, Colin, created a comprehensive collection of sprites that we were able to use for our game tiles. In order to get the tiles to look consistent, every tile has to analyze the eight tiles that surround it--our algorithm then selects the appropriate sprite to display.

In order to successfully achieve this, our algorithm has to cover a **large** amount of cases--256 (2^8, since each tile analyzes the eight surrounding spaces and returns a boolean) to be exact. This leaves a ton of potential errors that could result in visual errors in the game's environment.

Watson cleverly tested for the potential errors (white-box) using **Haskell**. He used list comprehension, and recursively analyzed each case using a set of rules to determine valid/invalid tiling. With less than 10 lines of code, Watson found **10** errors in our tiling algorithm.

### C# Tile Generation Testing

Our tile's random generation algorithm does a great job at making varied terrain on each instantiation, but random generation can make it rather tricky to debug any test for any issues in the tile generation. In order to test for visual errors in our tile generation, **we created a hard-coded static ruleset that generates a non-random static terrain on each instantiation.**

Having a static environment for testing allowed us to examine any bugs that we can easily reproduce and identify. If we know the input from our code is always the same, we know that the output (including any errors!) will always be the same. **This testing procedure allows us to accurately identify any errors in our tile sprite generation.** Although the error logs are not verbose, this convenient visualization helped us fix our game's visuals.

### Other Testing Strategies
Unity's usage of the Inspector allowed easy access and viewing of values at any point in the game instance. This allowed being able to see the following things:
* If or where a player has spawned
* If or where an exit has spawned
* Force-edits of values to try other different test situations (e.g. What happens when I run out of MP? Can I still use my spell?)
* Debug messages on the console. (This also includes collapse options to see how successive such messages appear)

Overall, Unity was an extremely useful outlet in being able to figure out any errors specifically. This allowed us to diagnose a bug in the system much faster, as long as everything compiled properly.