I made the box selection perform two simultaneous actions. In the game level, it draws an invisible “bound” box, which checks for selectable units within itself. 

The two opposite corners (ex: top N-E and bottom S-W) then serve as reference to render a GUI rectangle, allowing adequate visualisation of the process. 

Highlighted units also project a texture on the ground, using a custom shader, a nice
alternative way to an enable/disable method (which I used on ground tiles).