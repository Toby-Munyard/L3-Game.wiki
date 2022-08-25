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
 //game variables
        var gameRun = true;
        var gameWin = false;
        var stageNumber = 1;
        var health = 3;
        var score = 0;
        var touchingPlatform = false;
        var Background1 = new Image();
        Background1.src = 'images/Background.png';
        var Background2 = new Image();
        Background2.src = 'images/Background2.png';
        var Background3 = new Image();
        Background3.src = 'images/Background3.jpg';
        var Background4 = new Image();
        Background4.src = 'images/Background4.png';
        var Background5 = new Image();
        Background5.src = 'images/Background5.jpg';
        var Stage1Bottom = new Image();
        Stage1Bottom.src = 'images/Stage1Bottom.png';
        var Stage2Bottom = new Image();
        Stage2Bottom.src = 'images/Stage2Bottom.png';
        var Stage3Bottom = new Image();
        Stage3Bottom.src = 'images/Stage3Bottom.png';
        var Stage4Bottom = new Image();
        Stage4Bottom.src = 'images/Stage4Bottom.png';
        var Stage5Bottom = new Image();
        Stage5Bottom.src = 'images/Stage5Bottom.png';

        //bottom of game
        var bXpos = 0;
        var bYpos = 520;

        //background variables
        var BackgroundWidth = 1000;
        var BackgroundHeight = 600;

        //player vars
        var pXpos = 0;
        var pYpos = 0;
        var pXSpeed = 5;
        var pYSpeed = 5;
        const P_SIZE = 40;
        PLAYERIMG = [];
        PLAYERIMG.src = [];

        //enemy vars
        var enemies = [];
        var setUp = true;
        var totalEnemies = 5;
        var enemyCounter = 0;
        // var eXpos = 200;
        // var eYpos = 300;
        // var eXSpeed = 5;
        // var eYSpeed = 5;
        // const E_SIZE = 20;

        //movement vars
        var leftKeyPressed = false;
        var upKeyPressed = false;
        var rightKeyPressed = false;
        var downKeyPressed = false;
        var spaceKeyPressed = false;

        //movement constants
        const LEFT_KEY = 37;
        const UP_KEY = 38;
        const RIGHT_KEY = 39;
        const DOWN_KEY = 40;
        const SPACE_KEY = 32;

        //platfrom vars
        var platforms = [];
        var totalPlatforms = 5;
        var platformCounter = 0;
        // var PlatformXPos = 500;
        // var PlatformYPos = 300;
        // var PlatformXWidth = 100;
        // var PlatformYHeight = 200;
        var coinXsource = 0;
        var coinYsource = 0;
        const COIN_WIDTH = 200;
        const COIN_HEIGHT = 300;
        var coinXpos = 0;
        var coinYpos = 0;
        const COIN_ACTUAL_WIDTH = 60;
        const COIN_ACTUAL_HEIGHT = 80;

        var coinSpriteArray = [];
        const COIN_SPRITES = 6;
        var coinSpriteNum = 0;
        var coinSpriteSheetCols = 0;
        var aniFrameRate = 0.1;