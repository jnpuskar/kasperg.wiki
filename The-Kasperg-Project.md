Welcome to Kasperg wiki!

This project attempts to solve the IQLink puzzle game. I received this game as a Christmas gift and soon I realized it will be more fun to solve it programatically than to go manually through all the levels. Finding the proper parametrization of the game was not trivial though. At the end I came up with the hexagonal model that implements rotation of pieces using addition in modulo 6. The algorithm used is a recursive back-tracking and the language of implementation is C++14. 

As this game belongs to the NP class of computational problems the state space gets huge. This project uses only very light heuristics to judge on the benefit of ech move and therefore there is still a room for major time improvement.  

The algorithm is able to find all the possible solutions to a given game as opposed to the game manual which includes only 1. 

![](https://github.com/jnpuskar/kasperg/blob/master/solver/pictures/IQLink.jpg)

**Here is the game setup example (#51)**
![](https://github.com/jnpuskar/kasperg/blob/master/solver/pictures/Kasperg51.PNG)

**... and here are the 3 solutions**

![](https://github.com/jnpuskar/kasperg/blob/master/solver/pictures/Kasperg51_1.PNG)
![](https://github.com/jnpuskar/kasperg/blob/master/solver/pictures/Kasperg51_2.PNG)
![](https://github.com/jnpuskar/kasperg/blob/master/solver/pictures/Kasperg51_3.PNG)