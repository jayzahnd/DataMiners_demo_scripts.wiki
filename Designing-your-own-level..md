One feature included into this tech demo is the ability for one to create their own level, using a simple drawing app such as Gale. There is however a number of rules to respect to ensure the level loads properly.

1. The most important one is to save the image in an uncompressed format, such as bitmap (.bmp, 8-bit is enough), as any slight deviation in the RGB values will throw off the _TerrainBuilder_ script.
2. After that, the colour code provided must be respected. That is why it is preferable to use a program that allows direct editing of the colours' RGB value.
3. For now, each tile/block in the game level is represented by 1 pixel when drawing.
4. Last, but not least, the base building where the player will start the level, must ALWAYS be drawn as a 3x3 square.


***

The colour code, as listed in TerrainBuilder_02.cs is the following:

* Black       (0, 0, 0, 255)         // Impassable

* Red         (255, 0, 0, 255)       // Hazard

* Dark red    (128, 0, 0, 255)       // Hazard WITH BLOCK on it

* Green       (0, 128, 0, 255)       // Clear

* Teal green  (0, 128, 128, 255)     // Clear WITH BLOCK on it

* Blue        (0, 0, 255, 255)       // Objective area

* Grey        (128, 128, 128, 255)   // Rough

* Dark grey   (64, 64, 64, 255)      // Rough WITH BLOCK on it

* Magenta     (255, 0, 255, 255)     // Base area


***

Here is an example of what a level image would look like before being processed by the terrainbuilder script:

![levemap_example_image](https://i.imgur.com/Nee8wnm.png)

Once the level is built and loaded, it should correspond to the image's layout AND start centred on the base building.

![properly_loaded_level](https://i.imgur.com/Mwkq8D8.png)