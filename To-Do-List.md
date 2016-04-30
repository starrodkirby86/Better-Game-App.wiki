## Preface

While I doubt this will serve as a good formal documentation of our group's individual progress on project work throughout the semester, I feel that it would be demonstrably useful to provide a semi-organized list of tasks that we are to do.

## February 02-08

### Watson

Watson has the most experience amongst our group in Unity, so much of his initial work in the project will be fairly light. However, since he is the project leader, he has to make sure our group clearly understands his vision before we begin development.

* Establish clear plan for initial project goals in preparation for first project check-in
* Research procedural generation in preparation for project development

### Colin

Colin has plenty computer science experience under his belt, which would ostensibly provide him with more tools during the development phase. However, we will need someone to create sprites and other visual assets for our games, and Colin could fill both of these roles excellently.

* Brainstorm ideas for artistic direction before creating visual assets
* Brush up on C#?

### Kevin

I am comfortable doing documentation (but not exclusively), and, considering this semester's emphasis on project testing, I should research software engineering testing procedures.

* Research black box/white box testing ahead of time
* Continue creating documentation
* Brush up on C#?

### Andy

Andy is the only member of our group that is not a returner from our previous group in CSCI 150, and as such, he has not used Unity before. Therefore, all he has to do is read about/have some hands-on experience with Unity.

* Download Unity and get some hands-on experience

## Concluding Notes

Though this is by no means necessary, Watson found a very extensive tutorial on how to create a 2-D game in Unity, and it would undoubtedly help accelerate our development if we watched some of the tutorial videos. The tutorial series can be found [here](https://unity3d.com/learn/tutorials/projects/2d-roguelike-tutorial).

## February 09-15

On February 9, we established a set of goals which were assigned to team members. We have decided that we will separate two major goals into their respective avenues--there will be research and work done on procedural generation of a playable map, and at the same time, there will be research and work done on creating an algorithm to randomly generate enemy and equipment statistics.

### Watson

As team leader, Watson will be overseeing both avenues of development to ensure that the implementation is similar to what was described in the designing phase.

### Colin

Colin will continue working on creating assets and materials for the game's aesthetics.

### Kevin

Kevin will be researching and implementing the randomly generated enemy and equipment statistics.

### Andy

Andy will be researching and implementing the procedural generation of playable terrain.

## February 16-22

In preparation for the first check-in with Dr. Liu, it would be ideal to focus our efforts this week on creating a demonstrable prototype of our basic ideas. Our best choice would probably be to create a functional prototype of a Unity program that can procedurally generate a random game map. Colin has already shown his visual assets, so we could probably just present those as the cherry-on-top during the check-in.

### Watson

Watson will probably create the initial Unity program and push it to the Github. There are also talks about us working on our project at the Hacktech Caltech event on Feb 26-28, so he would have to talk to his Hacktech team members about that idea.

### Colin

Colin will continue working on creating interesting ideas for visual assets that we could use in the game.

### Kevin

Like Watson, Kevin will have to talk to his Caltech Hacktech team members about possibly breaking off and working with Watson on the project during the Hacktech event. Kevin will also read about how to implement randomized game elements.

### Andy

Andy will continue reading articles and other resources pertaining to procedural generation, and perhaps, he could introduce some base classes to the Unity program.

## Feb 23-29

Coincidentally, Watson and I (Kevin) will be attending the Caltech Hacktech event from February 26-28, and we are heavily considering working on our CSCI 152 project as a duo to prepare for the first check-in. The event consists of 36 uninterrupted hours of coding, so if we work diligently, we can get a huge head-start on our CSCI 152 project.

Otherwise, everything from the previous week is still in effect; Colin will work on visual assets, and Andy will continue researching procedural generation.

## Mar 01-07

As mentioned previously, we decided to work on our CSCI 152 project at the Caltech Hacktech event, and our team made substantial progress in our initial implementation. Not only do we have something to show for the project check-up this coming week, we have also established some algorithm implementation ideas that rely on the content taught in CSCI 152.

What we currently have working is a procedural generating algorithm that creates a playable map based on pure randomization. To create a playable map, we drew inspiration from cellular automata principles, and applied that to two different tile sets: one tile that the player can walk on, and one that the player cannot walk on (in other words, walls/boundaries).

For the next week, we are planning in implementing at least one more procedural generation algorithm and using a derived class to modularly apply procedural generation algorithms, creating a playable character with movement controls, and creating more assets.

### Watson

Watson will work on creating a playable character that properly interacts with the playable map.

### Colin

Colin will be creating more visual assets for the project (noticing a pattern?).

### Kevin

Kevin will be helping Watson implement the playable character into the game environment.

### Andy

Andy will be implementing a second procedural generation algorithm that can be applied to a base procedural generation class.

## Early April

Whew, quite a bit has happened since the previous to-do check-in--namely, we have successfully implemented a working character movement script. The playable character properly interacts with the procedurally generated terrain, and collides with the walls while properly moving on the walkable terrain.

Our next set of goals is essentially refining what we currently have working, adding a few new features, and beginning the formal testing and documentation phase.

### Watson

Watson will be working on refactoring our current code to reduce dependencies and increase cohesion. Some of our solutions can be significantly improved for better scalability and readability.

### Colin

Colin will continue working on visual assets for the game. Notably, the character does not have a walking animation, so that could be the first visual implementation for this week.

### Kevin

Kevin will begin researching Unity's testing tools to see how they can be used for formal testing. He will also begin the formal documentation phase (UML tools).

### Andy

Andy will help Watson with refactoring and implementing more features such as better character movement and player actions.

## Late April/Early May

With only a week left until presentation day, and less than twenty days until the hard deadline for any contributions to our project, what our team will be focusing on will be implementing the final touches to our game's functionality, and implementing unit tests. Currently, random environments are properly generated using a variety of generation algorithms that we have implemented by hand, enemies are properly randomly generated and automatically move when given simple instructions, and the player can move around the map.

The few things we have to finish in regards to game functionality are as follows: create an interaction between the player and the enemy, and create the ability to load new levels when a set amount of requirements are satisfied.

Concerning unit testing, Kevin has created a branch where he will be testing various elements of the project. This includes the code itself (white-box) and the objects within Unity that interact with the code base. Unity has testing tools that cover a wide base of possible testing scenarios. More info on this can be found on our Unit Testing page.

### Watson

Watson will do a final sprint to add the previously mentioned game functionality features. This includes the enemy-player behavior and level generation.

### Kevin

Kevin will be working on Unity Unit Testing and cleaning up the documentation.

### Colin

Colin will be working with Watson on the visual side of things; if new visual assets are required, Colin will make awesome stuff from scratch.

### Andy

Andy will be helping Watson finish the final touches to the project in preparation for the presentation.