Welcome to the L3-Game wiki!<br>
**Game Idea**<br>
My game will be a 2d platformer within a small arena. The objective will be to make it to the far right side of the arena as enemies fly down and try to hit the player. The enemies will be infinitely respawning until the player health drops below zero. Once the player passes 5 stages the game will put up a win screen. If the player dies before completing every stage a lose screen will be put up.<br>
**Movement**<br>
Movement will include left and right as well as up and down movement using arrow keys. Gravity will also pull the player down when they are not actively moving up.<br>
**How do you win?** <br>
Completing 5 stages and triggering the win screen. Collecting more 'coins' than was collected previous may also be considered as a win. <br>
**How do you lose** <br>
You get hit by too many enemies and your 'health' variable drops below zero.<br>
**Controls** <br>
Left and right arrow keys will move the player left and right. Up and down arrow keys will more the player up and down.<br>
**Difficulty** <br>
The game will have 3 difficulties, easy, medium and hard. The harder the difficulty the more enemies will fall in each level.<br>
**Variables** <br>
 //game variables<br>
        var gameRun = true;<br>
        var gameWin = false;<br>
        var stageNumber = 1;<br>
        var health = 3;<br>
        var score = 0;<br>
        var touchingPlatform = false;<br>
        var Background1 = new Image();<br>
        Background1.src = 'images/Background.png';<br>
        var Background2 = new Image();<br>
        Background2.src = 'images/Background2.png';<br>
        var Background3 = new Image();<br>
        Background3.src = 'images/Background3.jpg';<br>
        var Background4 = new Image();<br>
        Background4.src = 'images/Background4.png';<br>
        var Background5 = new Image();<br>
        Background5.src = 'images/Background5.jpg';<br>
        var Stage1Bottom = new Image();<br>
        Stage1Bottom.src = 'images/Stage1Bottom.png';<br>
        var Stage2Bottom = new Image();<br>
        Stage2Bottom.src = 'images/Stage2Bottom.png';<br>
        var Stage3Bottom = new Image();<br>
        Stage3Bottom.src = 'images/Stage3Bottom.png';<br>
        var Stage4Bottom = new Image();<br>
        Stage4Bottom.src = 'images/Stage4Bottom.png';<br>
        var Stage5Bottom = new Image();<br>
        Stage5Bottom.src = 'images/Stage5Bottom.png';<br><br>//bottom of game<br>
        var bXpos = 0;<br>
        var bYpos = 520;<br><br>
        //background variables<br>
        var BackgroundWidth = 1000;<br>
        var BackgroundHeight = 600;<br><br>
        //player vars<br>
        var pXpos = 0;<br>
        var pYpos = 0;<br>
        var pXSpeed = 5;<br>
        var pYSpeed = 5;<br>
        const P_SIZE = 40;<br>
        PLAYERIMG = [];<br>
        PLAYERIMG.src = [];<br><br>
        //enemy vars<br>
        var enemies = [];<br>
        var setUp = true;<br>
        var totalEnemies = 5;<br>
        var enemyCounter = 0;<br><br>
        //movement vars<br>
        var leftKeyPressed = false;<br>
        var upKeyPressed = false;<br>
        var rightKeyPressed = false;<br>
        var downKeyPressed = false;<br>
        var spaceKeyPressed = false;<br><br>
        //movement constants<br>
        const LEFT_KEY = 37;<br>
        const UP_KEY = 38;<br>
        const RIGHT_KEY = 39;<br>
        const DOWN_KEY = 40;<br>
        const SPACE_KEY = 32;<br><br>
        //platfrom vars<br>
        var platforms = [];<br>
        var totalPlatforms = 5;<br>
        var platformCounter = 0;<br>
        var coinXsource = 0;<br>
        var coinYsource = 0;<br>
        const COIN_WIDTH = 200;<br>
        const COIN_HEIGHT = 300;<br>
        var coinXpos = 0;<br>
        var coinYpos = 0;<br>
        const COIN_ACTUAL_WIDTH = 60;<br>
        const COIN_ACTUAL_HEIGHT = 80;<br>
        var coinSpriteArray = [];<br>
        const COIN_SPRITES = 6;<br>
        var coinSpriteNum = 0;<br>
        var coinSpriteSheetCols = 0;<br>
        var aniFrameRate = 0.1; <br><br>
**Functions**<br>
 player.move();<br>
Allows the player to move using the arrow keys, run through the "player" JavaScript file, hence the player. in the function name.<br>
              player.collide();<br>
Stops the player from leaving the canvas, run through the "player" JavaScript file, hence the player. in the function name.<br>
                GameEnd();<br>
Detects if the 'health' variable is at or below 0 and if it is then the game ends and puts up the "lose" screen.<br>
                bottomCollision();<br>
Detects if the player is touching the point of the canvas where the floor art is, and stops player from moving any further down if they are.<br>
                NewLevel();<br>
If the player's xPos exceeds the canvas width the stageNumber is increased which then loads new background and floor art, changing the art style for each stage works with changeStyle().<br> 
                changeStyle();<br>
Works with NewLevel(), changes the art on the background and floor of the canvas to give each stage a new and unique feel for the player.<br>
                player.draw();<br>
Draws the player on the canvas, allowing them to be seen and controlled, run through the "player" JavaScript file, hence the player. in the function name.<br>
                makeEnemy();<br>
Array that runs and spawns the enemies that the player must dodge during the game, decides random speed for enemies and has spacing to ensure all enemies don't spawn in the same place.<br>
                makecoin();<br>
Array that runs and spawns coins that the player must collect during the game to increase their score, has randomness in the x and y pos to allow for each run through of the game to feel slightly different and mean the player won't move the same way every time. Also has gaps/spacing to make sure the coins don't spawn on top of each other.<br>
                coinAnimation();<br>
Runs the vars and loops that allow the coinSpriteSheet to be animated and played on top of coin x and y pos to give the impression to the player that the coins are spinning, adding visual appeal.<br>
                drawCoins();<br>
Uses the drawSprite function to draw coins on the canvas using coin vars and some private coins. variables.
                CoinHit();<br>
Detects both the coins and players positions on the canvas and if there is overlap coin will be moved above the canvas where the player cannot touch it again and increases the 'score' variable by one for each coin picked up.<br>
                topCollision();<br>
Stops the player from escaping out the top of the canvas by detecting the players yPos compared to the canvas height.<br>
drawImg(src, x, y, w, h) {<br>
canvasContext.drawImage(src, x, y, w, h);<br>
};<br>
Allows the drawing of images on the canvas, meaning things like sprite animation can be done smoothly.<br>
function drawSprite(img, sX, sY, sW, sH, dX, dY, dW, dH) {<br>
canvasContext.drawImage(img, sX, sY, sW, sH, dX, dY, dW, dH);<br>
};<br>
Uses the drawImg function to allow for sprite animation by moving the x and y pos of what is being drawn to use a sprite sheet. <br><br>
**Classes**<br>
player.js<br>
Separate JavaScript class used in creating the player, who is controlled when playing the game.<br>
enemy.js<br>
Separate JavaScript class used in creating the enemies, the enemies attempt to hit the player and player must dodge them to make sure their 'health' does not drop below 1, causing the game to end.<br>
coin.js<br>
Separate JavaScript class used in creating the coins, picked up by the player throughout the game in order to increase their "score" variable.