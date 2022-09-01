**Variables** <br>
 //game variables<br>
        var gameRun = true;<br>
        var gameWin = false;<br>
        var stageNumber = 1;<br>
        var health = 3;<br>
        var score = 0;<br>
        var touchingPlatform = false;<br><br>
                //art constants<br>
        const BACKGROUND_1 = new Image();<br>
        BACKGROUND_1.src = 'images/Background.png';<br>
        const BACKGROUND_2 = new Image();<br>
        BACKGROUND_2.src = 'images/Background2.png';<br>
        const BACKGROUND_3 = new Image();<br>
        BACKGROUND_3.src = 'images/Background3.jpg';<br>
        const BACKGROUND_4 = new Image();<br>
        BACKGROUND_4.src = 'images/Background4.png';<br>
        const BACKGROUND_5 = new Image();<br>
        BACKGROUND_5.src = 'images/Background5.jpg';<br>
        const STAGE_1_BOTTOM = new Image();<br>
        STAGE_1_BOTTOM.src = 'images/Stage1Bottom.png';<br>
        const STAGE_2_BOTTOM = new Image();<br>
        STAGE_2_BOTTOM.src = 'images/Stage2Bottom.png';<br>
        const STAGE_3_BOTTOM = new Image();<br>
        STAGE_3_BOTTOM.src = 'images/Stage3Bottom.png';<br>
        const STAGE_4_BOTTOM = new Image();<br>
        STAGE_4_BOTTOM.src = 'images/Stage4Bottom.png';<br>
        const STAGE_5_BOTTOM = new Image();<br>
        STAGE_5_BOTTOM.src = 'images/Stage5Bottom.png';<br><br>//bottom of game<br>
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
        //coin vars<br>
        var coins = [];<br>
        var totalcoins = 5;<br>
        var coinCounter = 0;<br>
        var coinXsource = 0;<br>
        var coinYsource = 0;<br>
        var coinXpos = 0;<br>
        var coinYpos = 0;<br><br>
        //coin constants<br>
        const COIN_WIDTH = 200;<br>
        const COIN_HEIGHT = 300;<br>
        const COIN_ACTUAL_WIDTH = 60;<br>
        const COIN_ACTUAL_HEIGHT = 80;<br><br>
        //coin animation vars & constants<br>
        var coinSpriteArray = [];<br>
        const COIN_SPRITES = 6;<br>
        var coinSpriteNum = 0;<br>
        var coinSpriteSheetCols = 0;<br>
        var aniFrameRate = 0.1;<br>