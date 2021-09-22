**What is the game**
- Space Invaders type game, where you will have to dodge or shoot incoming enemies. You will also have the option to shoot them. 3 levels to choose from, which will affect the speed of enemy movement and number of enemies. Enemies will start from different positions with different speeds. The number of bullets you get will depend on the level you choose (40 for level 1, 35 for level 2, 30 for level 1). Your aim is to shoot and avoid as many enemies as you can, collect as many comets as you can, and remain alive (you have 3 lives) for as much time as possible. 

**How do you win/lose**
- You have 3 lives. Each time an enemy touches you, you lose a life and lose 4 points. You will get points for the time you stay alive (1 point per second) and also the enemies you destroy (3 points per enemy). For every blue comet you touch, you will get 5 bullets and an extra 2 added to your score. You can't 'win' but you can get a high score. 

**What keys are used to play**
- left arrow key to move left
- right arrow key to move right
- up arrow key to move up
- down arrow key to move down
- space bar to shoot

**What vars, constants and functions are needed**

**Variables and Constants**

- var canvas
- var canvasContext

- var playerXpos = num
- var playerYpos = num
- const PLAYER_SIZE = num
- var playerXspeed = num
- var playerYspeed = num

- var enemyXpos = num
- var enemyYpos = num
- const ENEMY_WIDTH = num
- const ENEMY_HEIGHT = num
- var enemyXspeed = num
- var enemyYspeed = num

- var cometXpos = num
- var cometYpos = num
- const COMET_WIDTH = num
- const COMET_HEIGHT = num
- var cometXspeed = num
- var cometYspeed = num

- var leftKeyPress = false;
- var rightKeyPress = false;
- var upKeyPress = false;
- var downKeyPress = false;
        
- const LEFT_KEY = 37;
- const RIGHT_KEY = 39;
- const UP_KEY = 38;
- const DOWN_KEY = 40;

- var player = new Image();
- var enemyImg = new Image();
- var cometImg = new Image();

- var highSpeed = num;
- var lowSpeed = num;

- var hit = false;

- var enemies = [];
- var bullets = [];
- var comets = [];

- var makingEnemies = true;
- var makingBullets = true;
- var makingComets = true;

- var totalBullets = num;
- var totalEnemies = num;
- var totalComets = num;

- var bulletCount = num;
- var remainingBullets = num;

- var lives = num;
- var seconds = num;
- var lifeCount = num;

- var enemy = {enemyXpos: enemyXpos, enemyYpos: enemyYpos, enemyXspeed: enemyXspeed, enemyYspeed: enemyYspeed, 
ENEMY_WIDTH: ENEMY_WIDTH, ENEMY_HEIGHT: ENEMY_HEIGHT}
- var bullet = {bulletXpos: bulletXpos, bulletYpos: bulletYpos, bulletYspeed: bulletYspeed, BULLET_SIZE:BULLET_SIZE}
- var comet = {cometXpos: cometXpos, cometYpos: cometYpos, cometYspeed: cometYspeed, COMET_WIDTH: COMET_WIDTH, COMET_HEIGHT: COMET_HEIGHT}


**Events**

keyPressed
//runs keyPressed function

keyReleased
//runs keyReleased function

**Functions**

window.onload = function
- set var canvas to the game canvas
- sets var canvasContext to 2d. This allows to draw objects/letters on the canvas.
- event listeners for pressing and releasing directional keys
- run mainloop 60 times per second
- asks username
- asks username again if user didn't enter username
- asks level
- asks level again if user didn't enter a valid level
- alert game instructions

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
* //if evt.keyCode == DOWN_KEY (which basically means if down key is pressed), make downKeyPress = true and carry out makeBullet()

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

setInterval
* //if lives > 0, then increase seconds by 1 every 1000 milliseconds (this will act as the score and increase by 1 every seconds)

makeEnemies
* //change enemyPos to a random number between 1 and 5 (so enemies come from mainly 5 parts of the canvas)
* //change enemyYpos to enemyPos multiplied by canvas.width/5 (randmoise x position)
* //change ENEMY_WIDTH to 25
* //change ENEMY_HEIGHT to 65
* //change enemyYpos to 0 - ENEMY_HEIGHT
* //change enemyXspeed to a random number between 4 and 8
* //change enemyYspeed to a random number between lowSpeed and highSpeed
* //enemy object properties are enemyXpos, enemyYpos, enemyXspeed, enemyYspeed, ENEMY_WIDTH, ENEMY_HEIGHT
* //push enemy object into enemies array

makeComets
* //change cometPos to a random number between 1 and 5 (so comets come from mainly 5 parts of the canvas)
* //change cometYpos to cometPos multiplied by canvas.width/4 (randmoise x position)
* //change COMET_WIDTH to 25
* //change COMET_HEIGHT to 65
* //change cometYpos to 0 - COMET_HEIGHT
* //change cometXspeed to a random number between 4 and 8
* //change cometYspeed to a random number between lowSpeed and highSpeed
* //enemy object properties are cometXpos, cometYpos, cometXspeed, cometYspeed, COMET_WIDTH, COMET_HEIGHT
* //push comet object into comets array

makeBullet
* //change BULLET_SIZE to 5
* //change bulltXpos to playerXpos + (PLAYER_SIZE/2) - BULLET_SIZE/2
* //change bulletYpos to playerYpos
* //change bulletYspeed to 20
* //bullet object properties are bulletXpos, bulletYpos, bulletYspeed, BULLET_SIZE
* //push bullet object into bullets array

bulletsRemaining
* //if bulletCount <= totalBullets, make remainingBullets = totalBullets - bulletCount. If not, make remainingBullets = 0;
* //basically, this function calculates how many bullets are remaining

drawBullet
* //for each bullet object in bullets array
* //draw a rectangle that has a X position of bulletXpos, Y position of bulletYpos, a width and height of BULLET_SIZE and white colour

drawEnemy
* //for each enemy object in enemies array
* //draw an image with a source of enemyImg, a X position of enemyXpos, Y position of enemyYpos, a width of BULLET_WIDTH and a height of BULLET_HEIGHT

enemyMove
* //for each enemy object in enemies array
* //if enemyYpos is greater than canvas.height (if out of the canvas)
* //change enemyYpos to 0 - ENEMY_HEIGHT
* //change enemyXpos to a random number between canvas.width and ENEMY_WIDTH
* //change enemyYspeed to a random number between highSpeed and lowSpeed
* //if player and enemy are overlapping (playerYpos <= enemy.enemyYpos + enemy.ENEMY_HEIGHT && playerYpos + PLAYER_SIZE >= enemy.enemyYpos && playerXpos <= enemy.enemyXpos + enemy.ENEMY_WIDTH && playerXpos + PLAYER_SIZE >= enemy.enemyXpos)
* //change enemyYpos to 0 - ENEMY_HEIGHT
* //change enemyXpos to a random number between ENEMY_WIDTH and canvas.width
* //change enemyYspeed to a random number between highSpeed and lowSpeed
* //if lives is greater than 0
* //reduce lives by 1
* //reduce score by 4

bulletMove
* //for each bullet object in bullets array
* //reduce bulletYpos by bulletYspeed
* //if bulletYpos is less than 0 (if out of the canvas)
* //delete the bullet
* //if a bullet is overlapping an enemy (bullet.bulletYpos < enemy.enemyYpos + enemy.ENEMY_HEIGHT && bullet.bulletYpos + bullet.BULLET_SIZE < enemy.enemyYpos && bullet.bulletXpos < enemy.enemyXpos + enemy.ENEMY_WIDTH && bullet.bulletXpos + bullet.BULLET_SIZE > enemy.enemyXpos)
* //change enemyYpos to 0 - ENEMY_HEIGHT
* //change enemyXpos to a random number between ENEMY_WIDTH and canvas.width
* //change enemyYspeed to a random number between highSpeed and lowSpeed
* //delete that bullet
* //remove enemy objects that are undefined (remove 'disappeared' enemies)
* //remove bullet objects that are undefined (remove 'disappeared' bullets)


