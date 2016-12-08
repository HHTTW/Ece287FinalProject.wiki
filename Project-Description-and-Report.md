**Idea**  
    Our idea for the project was to design a simple arcade game and implement it on the Altera DE2-115 board. We were looking at the idea of Pong that had been used before, but decided that we would like to implement a game that had not been done before. 
 
**About the Game**  
      Ultimately we decided to create our own game for the project.  Being a fan of football I chose to create a simple one vs one football game.  The rules of the game are simple
* One player has possession of the ball at a time
* The player with possession of the ball scores if they make it to the opposing endzone
* If the defending player manages to "tackle" the offensive player the possession will change and the players will reset  
* If the offensive player runs out-of-bounds the possession will change and the players will reset
* To "tackle" the offensive player, the defending player must completely cover the offensive players "character"  
* The possession of the ball is shown by the player with possession having a circular symbol below their character  

**Implementing**  
       We chose to use the keyboard to control the player's movements. We decided to have each player have 4 control buttons that would each move the player slightly in that direction.  For the left player those keys on the keyboard are W,A,S,D. And for the right player those keys are I,J,K,L.  We also realized that other control inputs would be helpful so we made B the key that begins and pauses the game, as well as M being the key that restarts the game.

**Known Issues**  
        The games as it is now does not have a final score that the players are trying to achieve.  We do not think this is a large issue because the players can agree on a score to achieve before the game begins. The keys used to input the movement commands cannot be held down by both players at the same time. If one player is inputting but the other is not then holding down a movement key will continuously move the player in that direction, but when a second input key is pressed by either player the original movement will stop. For the purpose of determining out of bounds the game will only reset and change possession when the circular symbol indicating the ball moves onto the white boundary lines. If the player with the ball moves out of bounds but the ball does not the possession will continue.  

