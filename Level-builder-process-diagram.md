I wanted Data Miners to give the player the ability to design/share their own challenges in a simple-to-grasp way. This is why I opted for a custom world builder instead of pre-built levels with no further editing possibility. The scripts begins by converting a raw image into a readable texture (this means that you do not need to manually enable read/write for every level image, just place a raw image and it should work).
Once properly set up, its goal would be to allow players to draw their own level, and launch them from the game's loading screen.

Here is a diagram illustrating how I set up the builder script, as well as how I worked around the texture read/write problem.

![Level builder process diagram](https://github.com/jayzahnd/DataMiners_demo_scripts/blob/master/Level%20builder%20diagram.png)