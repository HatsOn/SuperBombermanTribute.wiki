[Back](GameSystem)

![](https://github.com/HatsOn/SuperBombermanTribute/blob/master/Pictures/Bomberman%20tiles/PJ/PJ.png)
![](https://github.com/HatsOn/SuperBombermanTribute/blob/master/Pictures/Bomberman%20tiles/PJ/PJ%20Side.png)
![](https://github.com/HatsOn/SuperBombermanTribute/blob/master/Pictures/Bomberman%20tiles/PJ/PJ%20Back.png)

This page belongs to the rules of the Player Controller. They are directly tied to other entities.

**Characteristics**
 - The Player starts with 6 lives. It is represented as 5 but the 0 live counts as well.
 - The player can pick up powerups and use them. The player can have and use multiple powerups   simultaneously. Meaning that the powerups affect the player, and having one doesn't exclude the others.
  - The player loses some powerups when one life is lost. Some powerups don't disappear. 


###Rules###

**Movement**
- The Player Character can move up, down, left,and right in a top view
  
  - He is subjected by the rules of [boundaries](GameManager), and the rules of [blocks blockage](GameManager) (you cannot trespass special objects such as walls)

  - If the player happen to run into a bomb explosion or an enemy bounding box the player loses a life


![](https://github.com/weprikjm/Bomberman/blob/master/Pictures/bombHurt.png)

![](https://github.com/weprikjm/Bomberman/blob/master/Pictures/bombHurt2.png)

**Placing Bombs**
- The player controller can place [bombs](bombs) where he stands. One bomb per tile can be placed.

 



[More Rules](GameManager2)





 
