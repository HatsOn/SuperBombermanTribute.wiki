[Back](GameSystem)

This page belongs to the rules of the game system itself. They are directly tied to other entities.


###Rules###

**Time**
- You lose a life everytime the time runs out. **Total Time (120 seconds)** per life
  
  - It is represented with squares on the top of the UI. And each square takes 8 seconds to finish

  - The time is represented by an advancing clock of 8 segments (8 different positions for each second)

  - Once one square is finished it turns black and the clock starts again 
  
  - During the transition from square to square there's an alarm hurry like sound played before damaging   the player.

  - There's one second delay at the beginning of the level before the clock starts running

 

![](https://github.com/weprikjm/Bomberman/blob/master/Pictures/BombermanTime.png)

  - Pressing pause (space) pauses the time (and the upper UI gets substituted by a pause screen


**Boundaries**

The player character and enemies can't move beyond the outer walls
 
 - If the player or enemy gets in contact with the wall (meaning that their size in pixels is the same as the tile) the character stops moving but the animation keeps running

![](https://github.com/weprikjm/Bomberman/blob/master/Pictures/bombermanGRIDWalls.png)





**Blockage**

Some Tiles are solid meaning that the player cannot go through them. Instead the player must go around them.

 - Feature: These walls have an offset that helps the player to smoothly transition from one side of the tile to another (circling around it). Visually, it's as the player diagonally moves.


![](https://github.com/weprikjm/Bomberman/blob/master/Pictures/OffsetCoolness.png)
 
[More Rules](GameManager2)



[Back](GameSystem)