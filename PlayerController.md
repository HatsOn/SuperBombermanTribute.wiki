[Back](GameSystem)

This page belongs to the rules of the Player Controller. They are directly tied to other entities.

**Characteristics**
 - The Player starts with 6 lives. It is represented as 5 but the 0 live counts as well.
 - The player can pick up powerups and use them. The player can have and use multiple powerups   simultaneously. Meaning that the powerups affect the player, and having one doesn't exclude the others.
  - The player loses some powerups when one life is lost. Some powerups don't disappear. 


###Rules###

**Movement**
- The Player Character can move up, down, left,and right in a top view
  
  - He is subjected by the rules of boundaries, and the rules of [blocks blockage](GameManager) (you cannot trespass    special objects such as walls)

  - If the player happen to run into a bomb explosion or an enemy bounding box the player loses a life

  - Once one square is finished it turns black and the clock starts again 
  
  - During the transition from square to square there's an alarm hurry like sound played before damaging   the player.

  - There's one second delay at the beginning of the level before the clock starts running

 

![](https://github.com/weprikjm/Bomberman/blob/master/Pictures/BombermanTime.png)

  - Pressing pause (space) pauses the time (and the upper UI gets substituted by a pause screen


**Boundaries**

The player character and enemies can't move beyond the outer walls
 
 - If the player or enemy gets in contact with the wall (meaning that their size in pixels is the same as the tile) the character stops moving but the animation keeps running




[More Rules](GameManager2)





 

