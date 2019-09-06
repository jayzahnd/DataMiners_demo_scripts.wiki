The way I ended up proceeding was to:

1. * first calculate the coordinates on the minimap render texture itself, 
2. * fire a ray onto the equivalent world space coordinate, 
3. * use this to update the main camera holder’s position.