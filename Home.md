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
        var aniFrameRate = 0.1; <br>
**Functions**<br>
 player.move();<br>
              player.collide();<br>
                playerStop();<br>
                GameEnd();<br>
                bottomCollision();<br>
                playerStop();<br>
                NewLevel();<br>
                changeStyle();<br>
                player.draw();<br>
                makeEnemy();<br>
                makecoin();<br>
                coinAnimation();<br>
                drawCoins();<br>
                CoinHit();<br>
                topCollision();<br>