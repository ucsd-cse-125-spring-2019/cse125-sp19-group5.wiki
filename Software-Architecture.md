# Game Structs
1. The Player:  
    * position = (x,y,z) coordinates of the player
    * velocity = the speed at which the player is moving. This will be used for the animation
    * id = the string name of the player. This name must be unique 
    * team = red team or blue team  
  
2. The Ball:  
    * position = (x,y,z) coordinates of the player
    * velocity = the speed at which the ball is moving. This will be used for the animation
    * id = the string name of the player. This name must be unique 
  
3. The Game:  
    * list of players
    * list of balls
    * list of walls
    * time_left = amount of time left in the game
    * score = tuple of both the red team score and the blue team score
 