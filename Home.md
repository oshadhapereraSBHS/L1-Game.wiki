**What is the game**
- Space Invaders type game, where you will have to dodge incoming enemies. You will also have the option to shoot them. 3 levels to choose from, which will affect the speed of enemy movement.

**How do you win/lose**
- You have 3 lives. Each time an enemy touches you, you lose a life. You will get points for the time you stay alive (1 point per second) and also the enemies you destroy (3 points per enemy). You can't 'win' but you can get a high score.

**What keys are used to play**
- left arrow key to move left
- right arrow key to move right
- up arrow key to move up
- down arrow key to move down
- space bar to shoot

**What vars, constants and functions are needed**

**Variables and Constants**

- var playerXpos = num
- var playerYpos = num
- const PLAYER_SIZE = num
- var playerXspeed = num
- var playerYspeed = num

- var enemyXpos = num
- var enemyYpos = num
- const ENEMY_SIZE = num
- var enemyXspeed = num
- var enemyYspeed = num

- var leftKeyPress = false;
- var rightKeyPress = false;
- var upKeyPress = false;
- var downKeyPress = false;
        
- const LEFT_KEY = 37;
- const RIGHT_KEY = 39;
- const UP_KEY = 38;
- const DOWN_KEY = 40;

**Functions**

colorRect
* //draws rectangle to get x position, y position, width, height and colour

