Welcome to Kasperg wiki!

The project is dedicated to solving the IQLink puzzle. I received this game as a Christmas gift and soon I realized it will be more fun to solve programatically rather than manually. Finding the proper parametrization of the game was not trivial though. At the end I came up with the hexagonal model that implements rotation of pieces using addition in modulo 6. 

![](https://github.com/jnpuskar/kasperg/blob/master/solver/pictures/IQLink.jpg)

I explored several algorithms to do the job. From elegant(but dead slow) recursive back-track running on 1 CPU thread over  attempt to employ more sophisticated heuristics (too expensive to compute for each step) to end up with embedded loops using fast bitwise operators for state matching that use all threads of given CPU. The last algorithm was then ported to run on NVIDA GPU card using CUDA SDK. The quest ends by running the code on several hundreds of Amazon GPU instances (each having 1,536 CUDA cores).   

As this game belongs to the NP class of computational problems the state space grows exponentially, soon reaching dimensions that cannot be tackled by any computing means. Even for a decent size of 12 pieces on 24 pins we observe high numbers of iterations and any unnecessary operation implies a major time delay. 

Below is a simplistic visualization console I implemented to display the problem setup and solution. Depicted is the most difficult game no. 120. Both CIqLinkBackTrackBrute and CIqLinkBackTrackHeuristic run for more than 24 hrs unsuccessfully due to high number of operations like recursion-stack copying and/or STL container usage. Optimized CIqLinkBackTrackHeuristic2 that precomputes possible moves and implements evaluation as a bitwise operation on all CPU cores runs for 17 seconds (Intel Core i7 CPU).


are the execution characteristics of solving the most difficult problem no. 120 on Intel Core i5 3350 @ 3.10 GHz (2 CPU Cores), GeForce GTX 460 (336 GPU Cores) and Amazon GPU Windows Instances cloud.

**Here is the game setup example (#51)**
![](https://github.com/jnpuskar/kasperg/blob/master/solver/pictures/Kasperg51.PNG)

**... and here are the 3 solutions**

![](https://github.com/jnpuskar/kasperg/blob/master/solver/pictures/Kasperg51_1.PNG)
![](https://github.com/jnpuskar/kasperg/blob/master/solver/pictures/Kasperg51_2.PNG)
![](https://github.com/jnpuskar/kasperg/blob/master/solver/pictures/Kasperg51_3.PNG)