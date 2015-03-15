[back](GameSystem)

**BOMBS**

![](https://github.com/weprikjm/Bomberman/blob/master/Pictures/Bomb.png)

**RULES**

- bombs can be placed where the player controller is. 
- After the Player Character places a bomb he can move. When he leaves his original tile, the bomb becomes solid (same as a wall tile) and the same principles apply. However this rule can be altered with certain [powerups](PowerUps).
- The bombs explode after 3 second mark, then a cross like shape animation takes place.
- The bomb deals damage to player characters, [enemies](Enemies) and walls.
  - If a PC gets hit, it loses a life.
  - If an enemy gets hit, it loses hitPoints or gets killed
  - If a wall gets hit, it is destroyed and after the destroy animation it disappears leaving a normal walkable tile under it.

![](https://github.com/weprikjm/Bomberman/blob/master/Pictures/explosion.png)
![](https://github.com/weprikjm/Bomberman/blob/master/Pictures/wallDestruction.png)

This mechanic is the main mechanic in the game. Destroying enemies, and walls, leads to the completion of the main objective (finding the portal when all the enemies are defeated) as well as finding powerUps to aid you in the completion of the enemy clearing mission.  



