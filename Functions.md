**Functions**<br>
 player.move();<br>
Allows the player to move using the arrow keys, run through the "player" JavaScript file, hence the player. in the function name.<br><br>
              player.collide();<br>
Stops the player from leaving the canvas, run through the "player" JavaScript file, hence the player. in the function name.<br><br>
                GameEnd();<br>
Detects if the 'health' variable is at or below 0 and if it is then the game ends and puts up the "lose" screen.<br><br>
                bottomCollision();<br>
Detects if the player is touching the point of the canvas where the floor art is, and stops player from moving any further down if they are.<br><br>
                NewLevel();<br>
If the player's xPos exceeds the canvas width the stageNumber is increased which then loads new background and floor art, changing the art style for each stage works with changeStyle().<br><br> 
                changeStyle();<br>
Works with NewLevel(), changes the art on the background and floor of the canvas to give each stage a new and unique feel for the player.<br><br>
                player.draw();<br>
Draws the player on the canvas, allowing them to be seen and controlled, run through the "player" JavaScript file, hence the player. in the function name.<br><br>
                makeEnemy();<br>
Array that runs and spawns the enemies that the player must dodge during the game, decides random speed for enemies and has spacing to ensure all enemies don't spawn in the same place.<br><br>
                makecoin();<br>
Array that runs and spawns coins that the player must collect during the game to increase their score, has randomness in the x and y pos to allow for each run through of the game to feel slightly different and mean the player won't move the same way every time. Also has gaps/spacing to make sure the coins don't spawn on top of each other.<br><br>
                coinAnimation();<br>
Runs the vars and loops that allow the coinSpriteSheet to be animated and played on top of coin x and y pos to give the impression to the player that the coins are spinning, adding visual appeal.<br><br>
                drawCoins();<br>
Uses the drawSprite function to draw coins on the canvas using coin vars and some private coins. variables.<br><br>
                CoinHit();<br>
Detects both the coins and players positions on the canvas and if there is overlap coin will be moved above the canvas where the player cannot touch it again and increases the 'score' variable by one for each coin picked up.<br><br>
                topCollision();<br>
Stops the player from escaping out the top of the canvas by detecting the players yPos compared to the canvas height.<br><br>
drawImg(src, x, y, w, h) {<br>
canvasContext.drawImage(src, x, y, w, h);<br>
};<br>
Allows the drawing of images on the canvas, meaning things like sprite animation can be done smoothly.<br><br>
function drawSprite(img, sX, sY, sW, sH, dX, dY, dW, dH) {<br>
canvasContext.drawImage(img, sX, sY, sW, sH, dX, dY, dW, dH);<br>
};<br>
Uses the drawImg function to allow for sprite animation by moving the x and y pos of what is being drawn to use a sprite sheet. <br><br>