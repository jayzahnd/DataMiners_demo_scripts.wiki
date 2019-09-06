This is the way the pathfinding is set up.

Credit: Sebastian Lague for helping me understanding how all this worked: https://www.youtube.com/channel/UCmtyQOKKmrMVaKuRXz02jbQ

Simple to implement, tough to optimise. The final pipeline works along those lines: upon receiving a move order from the player, the unit sends a “PathRequest” to the PathFinderRequestManager.cs, which proceeds to enqueue it for processing by the main pathfinding calculating script (which does so using multiple threads to speed the process and prevent clogging). The processed “PathResult” is then fed back to the manager, which enqueues it to be sent back to the unit, which then will follow the path when called back.
One thing to note is that, to optimise the A* process even further, I have learned to use the power of heap calculations.

![Pathfinding script diagram](https://github.com/jayzahnd/DataMiners_demo_scripts/blob/master/Pathfinding%20Diagram.png)