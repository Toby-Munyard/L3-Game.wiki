Welcome to the L3-Game wiki!<br>
**Game Idea**<br>
My game will be a 2d platformer within a small arena. The objective will be to make it to the far right side of the arena as enemies fly down and try to hit the player. The enemies will be infinitely respawning until the player health drops below zero. Once the player passes 5 stages the game will put up a win screen. If the player dies 3 times before completing every stage their health variable will drop below zero and a lose screen will be put up.<br><br>
**Movement**<br>
Movement will include left and right as well as up and down movement using arrow keys. Gravity will also pull the player down when they are not actively moving up.<br><br>
**How do you win?** <br>
Completing 5 stages and triggering the win screen. Collecting more 'coins' than was collected previous may also be considered as a win. <br><br>
**How do you lose** <br>
You get hit by too many enemies and your 'health' variable drops below one. Having the threshold be anything <1 means that boundary cases can be ruled out.<br><br>
**Controls** <br>
Left and right arrow keys will move the player left and right. Up and down arrow keys will more the player up and down. Gravity will also be pulling the player down whenever they move above the bottom of the canvas.<br><br>
**Difficulty** <br>
The game will have 3 difficulties, easy, medium and hard. The harder the difficulty the more enemies will fall in each level. The enemies speed will also increase with the difficulty, making them harder to dodge.<br><br>
**Feedback**<br>
It was suggested that a intro screen to my game may make it more visually appealing. As a response to this feedback I created the intro.html and styles.css files to allow me to make the game more visually appealing and listen to this feedback. These files included background art and colours fitting the theme of the game controlled through grids. Now when you boot up the game you are greeted by a intro screen and must click a button before the real game on game.html is played for the player. These improvements mean the player is not just thrown into the game with no explanation as to what is happening or how to play. This greatly improves that experience for the player and makes the game more fun and visually appealing for anyone looking to play it.<br><br>

**Describe 2 relevant implications**<br>
Functionality = ensuring that the program functions consistently in all cases without bugs or ambiguity. <br>
Aesthetics = ensuring that the program has an attractive art style that is easy on the eyes and will not bore the user. This also allows the enemies and pickups the player is trying to avoid and collect pop out from the background making the game better.  <br><br>
**Explaining 2 relevant implications**<br>
Functionality = This is to ensure the users can all consistently get the most out of the experience when using a game or program.    <br>
Aesthetics = This is so all users can have a more enjoyable experience when using my game. Also so all my users can clearly tell what is what when they first load into the game and aren't slowed down by unclear visuals or overcrowded asthetics.<br><br>
**Addressing 2 relevant implications**<br>
Functionality = I provided and written instructions alongside the gameCanvas and the intro screen when the game first boots, so users know the keys and the goal of the game. I also tested every stage of the game to ensure all bugs were fixed by the time the game was completed. <br>
Aesthetics = The style of sprites stick out against the background while maintaining the same sort of art style (pixelated). The sprites are also purposely made of bright colours that contrast with the background. This is to make the objective obvious and help the player to complete their goal.
<br>

**How planning and trialing helped my result** <br>
Without constant planning and work arounds when presented with an error my game would not be where it is now. Several errors changed the way I wrote my code resulting in a more concise and high quality end result. An example of this is removing all the code accepting letters in my difficulty selection prompt, if (difficulty == '1' || difficulty == '2' || difficulty == '3') {
                pass = true;
            } took the place instead removing the need for players to type the difficulty they wanted, this means and players with dyslexia will have a much easier time while cutting down unnecessary code.

The game had a lot of parts to it that I hadn't originally accounted for and it wasn't until I encountered them in the programming project did I slowly learn how big a problem really was. My first approach to solving some of these problems was having the problems broken down into smaller parts and taking the program on in parts, this helped keep my project process on track and focused. I believed this made me far more productive and solutions focused, without the GitHub platform I would have felt more lost and unsure of what were the next best steps to take in order to keep the project moving. I will use this approach in my projects more often as it does make a difference. Constantly ticking off parts of my project piece by piece helped to keep me focused and made me feel like I was making progress. GitHub kept me on track at all times and it is thanks to this I was able to present a high quality final result.