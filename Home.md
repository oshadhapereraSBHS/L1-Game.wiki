**What is the game**
- Space Invaders type game, where you will have to dodge or shoot incoming enemies. You will also have the option to shoot them. 3 levels to choose from, which will affect the speed of enemy movement and number. Enemies will start from different positions with different speeds.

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

**Events**

keyPressed
//runs keyPressed function

keyReleased
//runs keyReleased function

**Functions**

colorRect
* //draws rectangle to get x position, y position, width, height and colour

drawImg
* //gets image by stating source, x position, y position, width and height

mainloop
* //runs 50 times per second and basically runs the game
* //if gameRun == true, then run all functions inside it
* //if gameRun == false, then show username and endgame score 

keyPressed
* //if evt.keyCode == LEFT_KEY (which basically means if left key is pressed), make leftKeyPress = true
* //if evt.keyCode == RIGHT_KEY(which basically means if right key is pressed), make rightKeyPress = true
* //if evt.keyCode == UP_KEY (which basically means if up key is pressed), make upKeyPress = true
* //if evt.keyCode == DOWN_KEY (which basically means if down key is pressed), make downKeyPress = true

keyReleased
* //if evt.keyCode == LEFT_KEY (which basically means if left key is pressed), make leftKeyPress = false
* //if evt.keyCode == RIGHT_KEY(which basically means if right key is pressed), make rightKeyPress = false
* //if evt.keyCode == UP_KEY (which basically means if up key is pressed), make upKeyPress = false
* //if evt.keyCode == DOWN_KEY (which basically means if down key is pressed), make downKeyPress = false

playerMove
* //if leftKeyPress == true and player X position > 0 (to stop the player from going out of the edge of the background), reduce player X position by player X speed
* //if rightKeyPress == true and player X position < canvas.width - player size (to stop the player from going out of the edge of the background), increase player X position by player X speed
* //if upKeyPress == true and player Y position > 0 (to stop the player from going out of the edge of the background), reduce player Y position by player Y speed
* //if downKeyPress == true and player Y position < canvas.height - player size (to stop the player from going out of the edge of the background), increase player Y position by player Y speed
