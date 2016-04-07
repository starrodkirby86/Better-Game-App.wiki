## Preamble

Seeing how this project is an application of all the software engineering principles that we have learned in CSCI 150/152, it would make sense that our group practice all that we have learned.

To clarify, most of the software engineering design principles we have been taught all have a common goal: make code that is modular and resistant to future errors. Code is rarely ever left as-is, and learning the techniques necessary to writing good code reduces development time and cost. 

From a businessman's perspective, this is crucial for a company that relies on producing software, as increased productivity has a direct effect on a software company's ability to make profit over a sustained duration.

From a programmer's perspective, writing good code reduces the amount of time required to initiate developers who are new to the software in question, and makes development a less stressful and more productive venture.

From a glance, it is apparent that learning how to write good code from the beginning is very much worth the effort, because poor code makes the development process a headache for everyone involved.

## Our Implementation

In our project, we have tried our best to write code that reflects what we have been taught in CSCI 150/152.

One of the key components in our project is procedural generation. We initially implemented this concept by applying cellular automata algorithms to a 2D array, but we also wanted to generate terrain with different algorithms to diversify the game design. To accomplish this, **we created an abstract class that uses polymorphism to take in different procedural generation algorithms.** 

With this implementation, we do not have to create different classes for each implementation and can reuse the same class for different algorithms. Refer to the room generation page to learn more about the details of our procedural generation algorithm.

In our project, we have separate C# scripts for the player combat statistics such as health and experience points and for the implementation of our player movement. However, in our player movement script, we need to refer to the player statistics. Rather than merge the scripts and create code that is difficult to read, **we created get and set functions and utilized C#'s auto-implementation feature to refer to variables in other scripts.** 

This technique keeps the data separated into their respective scripts to improve readability, but still allows us to pass in variables from outside scripts. Regarding the auto-implementation feature of C#, a C++ programmer may already know about get and set functions, and how they **increase encapsulation and reduce dependencies.** C# allows programmers to implement get and set without having to create functions, and does so by automatically figuring out which variables to use when get and set are called.