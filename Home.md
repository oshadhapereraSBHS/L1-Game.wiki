# Planning
**What is the game**
- Space Invaders type game, where you will have to dodge or shoot incoming enemies and survive for as much time as possible. You will also have the option to shoot them. 3 levels to choose from, which will affect the speed of enemy movement and number of enemies. Enemies will start from different positions with different speeds. The number of bullets you get will depend on the level you choose (40 for level 1, 35 for level 2, 30 for level 1). Your aim is to shoot and avoid as many enemies as you can, collect as many comets as you can, and remain alive/survive (you have 3 lives) for as much time as possible. 

**How do you win/lose**
- You have 3 lives. Each time an enemy touches you, you lose a life and lose 4 points. You will get points for the time you stay alive (1 point per second) and also the enemies you destroy (3 points per enemy). For every blue comet you touch, you will get 5 bullets and an extra 2 added to your score. You can't 'win' but you can get a high score. Score will be calculated using time spent alive, number of comets and enemies hit by player and number of  enemies shot by player. Ultimately, the goal should be to survive for as much as possible, avoid and shoot enemies and collect comets to get a higher score. High score will be calculated to urge players to try to beat their previous scores.

**Movement**
- Player - moves left, right, up and down depending on input from directional keys
- Enemies - moves vertically downwards
- Bullets - moves vertically upwards on input from space bar
- Comets - moves diagonally downwards

**Controls**
- Directional keys to move the player left, right, up, down
- Space bar to shoot

**What keys are used to play**
- left arrow key to move left
- right arrow key to move right
- up arrow key to move up
- down arrow key to move down
- space bar to shoot

# Trialling/Making changes

Decided to change number of enemies based on level. Decided to add new object 'comet' which the player can collect to increase the score and increase available bullets. Tried making the enemies do diagonally AND vertically but then decided that it would be too hard and might confuse the user, in addition to making the game more cluttered and reduce its aesthetics. Also tried adding images for bullets - instead of rectangles - but this again increased the cluttering and complexity and made it hard to focus on the player and enemy. Total enemy numbers were also decided after multiple trials to find out which would suit each level best. Increase score by 1 every 0.5 second (this is to give better variation in scores and emphasize the importance of surviving for as much time as possible) - initially, I was planning to increase score by 1 every 1 second. Also added a cancel button to 'play again' so the user can choose to not play again.

# Variables, constants, functions

**Variables and Constants**

- var canvas
- var canvasContext

player vars
- var playerXpos = num
- var playerYpos = num
- const PLAYER_SIZE = num
- var playerXspeed = num
- var playerYspeed = num

enemy vars
- var enemyXpos = num
- var enemyYpos = num
- const ENEMY_WIDTH = num
- const ENEMY_HEIGHT = num
- var enemyXspeed = num
- var enemyYspeed = num

comet vars
- var cometXpos = num
- var cometYpos = num
- const COMET_WIDTH = num
- const COMET_HEIGHT = num
- var cometXspeed = num
- var cometYspeed = num

key presses
- var leftKeyPress = false;
- var rightKeyPress = false;
- var upKeyPress = false;
- var downKeyPress = false;

key codes
- const LEFT_KEY = 37;
- const RIGHT_KEY = 39;
- const UP_KEY = 38;
- const DOWN_KEY = 40;

images
- var player = new Image();
- var enemyImg = new Image();
- var cometImg = new Image();
- var bgImg = new Image();

speeds
- var highSpeed = num;
- var lowSpeed = num;

vars for making objects
- var makingEnemies = true;
- var makingBullets = true;
- var makingComets = true;

totals
- var totalBullets = num;
- var totalEnemies = num;
- var totalComets = num;

counting bullets
- var bulletCount = num;
- var remainingBullets = num;

lives/scores
- var lives = num;
- var score = num;
- var lifeCount = num;

- var gameStart = false;

var for username and lives
- var username = ""
- var level = ""
        
vars for score/life/bullet increments/decrements
- var playerHitEnemyScore = 4;
- var playerHitCometScore = 2;
- var playerHitCometBullets = 3;        
- var bulletHitEnemyScore = 3;

**arrays**
- var enemies = [];
- var bullets = [];
- var comets = [];

**objects in arrays**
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
- asks username until user enters one
- converts level to lowercase
- asks level until user enters valid one
- alert game instructions
- make gameStart = true
- if level == easy, give player 40 bullets
- if level == medium, give player 35 bullets and have 8 enemies on the screen at a time
- if level == hard, give player 30 bullets and have 5 enemies on the screen at a time with a random speed between 6 and 14


colorRect
* //draws rectangle to get x position, y position, width, height and colour

drawImg
* //gets image by stating source, x position, y position, width and height

start
- if lives is smaller than 1, make gameStart = false

mainloop
* //runs 60 times per second and basically runs the game
- draws background image
* //if gameRun == true,
- draw player, enemies, bullets, comets
- show score, bullets and lives
- make enemies, bullets and comets by looping through the respective array
- move player, bullet, enemy and comet
* //if gameRun == false, then show endgame score
- then after 1 second, asks he user whether they want to play again - reload page if they say yes, do nothing if they say no

keyPressed (registers which key is pressed)
* //if evt.keyCode == LEFT_KEY (which basically means if left key is pressed), make leftKeyPress = true
* //if evt.keyCode == RIGHT_KEY(which basically means if right key is pressed), make rightKeyPress = true
* //if evt.keyCode == UP_KEY (which basically means if up key is pressed), make upKeyPress = true
* //if evt.keyCode == DOWN_KEY (which basically means if down key is pressed), make downKeyPress = true and carry out makeBullet() and increase bulletCount by 1

keyReleased (registers which key is released)
* //if evt.keyCode == LEFT_KEY (which basically means if left key is pressed), make leftKeyPress = false
* //if evt.keyCode == RIGHT_KEY(which basically means if right key is pressed), make rightKeyPress = false
* //if evt.keyCode == UP_KEY (which basically means if up key is pressed), make upKeyPress = false
* //if evt.keyCode == DOWN_KEY (which basically means if down key is pressed), make downKeyPress = false

playerMove (basically moves the player according to the directional keys and not letting the player out of the screen)
* //if leftKeyPress == true and player X position > 0 (to stop the player from going out of the edge of the background), reduce player X position by player X speed
* //if rightKeyPress == true and player X position < canvas.width - player size (to stop the player from going out of the edge of the background), increase player X position by player X speed
* //if upKeyPress == true and player Y position > 0 (to stop the player from going out of the edge of the background), reduce player Y position by player Y speed
* //if downKeyPress == true and player Y position < canvas.height - player size (to stop the player from going out of the edge of the background), increase player Y position by player Y speed

setInterval 
* //keeps score
* //if lives > 0, then increase score by 1 every 1000 milliseconds (this will act as the score and increase by 1 every seconds)

highscore
* //make current score highscore if current score > high score
* //make highscore = 0 if it equals null

makeEnemies (recalculates enemy properties and pushes it into array as an object)
* //change enemyPos to a random number between 1 and 5 (so enemies come from mainly 5 parts of the canvas)
* //change enemyYpos to enemyPos multiplied by canvas.width/5 (randmoise x position)
* //change ENEMY_WIDTH to 25
* //change ENEMY_HEIGHT to 65
* //change enemyYpos to 0 - ENEMY_HEIGHT
* //change enemyXspeed to a random number between 4 and 8
* //change enemyYspeed to a random number between lowSpeed and highSpeed
* //enemy object properties are enemyXpos, enemyYpos, enemyXspeed, enemyYspeed, ENEMY_WIDTH, ENEMY_HEIGHT
* //push enemy object into enemies array

makeComets (recalculates comet properties and pushes it into array as an object)
* //change cometPos to a random number between 1 and 5 (so comets come from mainly 5 parts of the canvas)
* //change cometYpos to cometPos multiplied by canvas.width/4 (randmoise x position)
* //change COMET_WIDTH to 25
* //change COMET_HEIGHT to 65
* //change cometYpos to 0 - COMET_HEIGHT
* //change cometXspeed to a random number between 4 and 8
* //change cometYspeed to a random number between lowSpeed and highSpeed
* //enemy object properties are cometXpos, cometYpos, cometXspeed, cometYspeed, COMET_WIDTH, COMET_HEIGHT
* //push comet object into comets array

makeBullet (recalculates bullet properties and pushes it into array as an object)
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

drawEnemy
* //for each comet object in comets array
* //draw an image with a source of cometImg, a X position of cometXpos, Y position of cometYpos, a width of COMET_WIDTH and a height of COMET_HEIGHT

enemyMove
* //for each enemy object in enemies array
* //if enemyYpos is greater than canvas.height (if out of the canvas) take enemy to top of canvas and randomise x pos and y speed
* //if player and enemy are overlapping  take enemy to top of canvas and randomise x pos and y speed
* //if lives is greater than 0, reduce lives by 1 and score by 4

bulletMove
* //for each bullet object in bullets array
* //reduce bulletYpos by bulletYspeed
* //if bulletYpos is less than 0 (if out of the canvas)
* //delete the bullet
* //if a bullet is overlapping an enemy, take enemy back to top of canvas and randomise x pos and y speed
* //delete that bullet
* // remove undefined enemies, bullets and comets

enemyMove
- for each comet object in comets array
- increase cometXpos by cometXspeed and cometYspedd by cometYpos
- if cometXpos is bigger than canvas.width or smaller than 0, mulitply x speed by -1 (bounces the comet)
- if out of screen(y pos > canvas.height), take comet back to top of screen and randomise x pos, y speed, x speed, and increase score by 2 and bullets by 3
- if overlapping player, take comet back to top of screen and randomise x pos, y speed, x speed

# Implications

## Functionality
- Functionality refers to ensuring that the game/programme function without bugs or obscurity/ambiguity consistently in all cases. This helps in improving user experience by ensuring the users will consistently get the most out of the experience when using the game/programme, and possibly return to use it again because of that good experience - this also means the user won't get frustrated and leave the programme with a bad impression because the game ran into a bug and stopped functioning. I have tested all parts and stages of the game to ensure there are no bugs or unclear parts and functions effectively. I have also provided alerts/instructions at the start of the game that explains the rules and goals of the game to help the users understand how to play the game (like which keys to press), what they're goals are (survive for as long as possible with a higher score) and the rules (what happens when they touch enemies, shoot them, etc). The initial planning was very helpful to get a general idea of the game and break the game down into manageable parts/larger targets. Then, the projects area helped in breaking this down into smaller parts that I could focus on one by one - this was useful to increase the efficiency and clarity because I could now do it step by step rather than going to tackle a whole game. This was also helpful to constantly evaluate these small steps and also view it both individually and as part of the big picture - this helped decide the next steps based on the short-term and end goals and also fix problems/bugs as they arose (because I was testing the game after each specific step/ticket), which ultimately contributed to improving the functionality of the game. The version control was also useful in viewing previous versions of the game when something went wrong because you could then go and get the older version and work from there - it was also helpful in instances where I wanted to evaluate the progression of the development by viewing the new version against the old one and decide whether I have improved the game or not, and whether I needed to further improve certain aspects.

## Aesthetics
- Aesthetics refers to the visual appearance of the programme and how the impact of the game can be improved through effective visual components. Aesthetics play a huge role in improving user experience by impacting how the user sees the game and how that user's experience will change according to the visual components of the game - for example, good aesthetics will mean the user will find the game more appealing, easily find what they are looking for (so the game components don't confuse them and they do not have to go searching for whether the score is displayed, etc). Good aesthetics creates a good impression on the user and will possibly make them play the game more and more. I have chosen images for the player (because it gives the game a personal aspect - the user will like to have an image for themselves rather than a rectangular box) and bullets and comets (because they are the items the user have to 'look for' and having an image makes it easier than trying to look for rectangular boxes). However, I have kept the bullets as small square shapes so it won't compete with the other images and clutter the screen - also, the user tend to look at the player position rather than bullets when shooting so the bullet is visually insignificant when compare dot the player. I have used blue colour for text to contrast with the black canvas, and I have added a shadow for end screen text to make it more appealing. I also chose contrating colours for comets and enemies so they can differentiate them easily. The colours also contrast against the black canvas. The planning was hugely important in helping to decide the colours and visual aspects based on the concepts of minimalist design, colour and contrast. This created a 'big picture' that I could use to visualise what the user would like to see in terms of visual aspects. The testing and projects area was helpful in refining these aspects - sometimes, I would see that the size of the player would clutter the screen and make it smaller, that some colours were too similar to the background so I made them brighter. This trialling also helped in deciding text sizes so they won't be too big or small. I refined the size of the bullets and the relative proportions of enemies and comets through trialling. I also changed the plain black canvas to an image of a starry sky (to go with the game's theme) to increase aesthetic appeal, but I still kept it dark, to contrast with the text and player, enemy, comet and bullet sprites. At the end, the combination of planning, testing and trialling helped in creating a big picture, addressing them individually and refining them to get a high-quality outcome by viewing them individually and as a whole, in terms of aesthetics. 