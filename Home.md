### The Kasperg project

This project is a simple win32 console application that solves the IQLink puzzle. Finding the proper parametrization of the game was not trivial. At the end I came up with hexagonal model that implements rotation of pieces using addition in modulo 6. The algorithm used is recursive back-tracking and the language of implementation is C++14. 

Also the application is able to find all the possible solutions to a given game as opposed to the game manual which includes only 1.

Here's the game:
![](https://github.com/jnpuskar/kasperg/blob/master/solver/pictures/IQLink.jpg)

Here is the game setup example (#51)
![](https://github.com/jnpuskar/kasperg/blob/master/solver/pictures/Kasperg51.PNG)

and here are the 3 solutions
![](https://github.com/jnpuskar/kasperg/blob/master/solver/pictures/Kasperg51_1.PNG)
![](https://github.com/jnpuskar/kasperg/blob/master/solver/pictures/Kasperg51_2.PNG)
![](https://github.com/jnpuskar/kasperg/blob/master/solver/pictures/Kasperg51_3.PNG)