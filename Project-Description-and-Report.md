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
* To see a YouTube video of us testing all of the controls and aspects of the game click [here](https://www.youtube.com/watch?v=aBIsmdzcxzM).

**Known Issues**  
        The games as it is now does not have a final score that the players are trying to achieve.  We do not think this is a large issue because the players can agree on a score to achieve before the game begins. The keys used to input the movement commands cannot be held down by both players at the same time. If one player is inputting but the other is not then holding down a movement key will continuously move the player in that direction, but when a second input key is pressed by either player the original movement will stop. For the purpose of determining out of bounds the game will only reset and change possession when the circular symbol indicating the ball moves onto the white boundary lines. If the player with the ball moves out of bounds but the ball does not the possession will continue.  
  ![](file:///Users/hongtingwang/Desktop/IMG_5524.JPG)
**Creating the Game**    
         The first issues we decided to work on for our project was how to receive inputs from the keyboard, and how to output the results from our game to the monitor.  Neither of us were sure how to do this at the beginning, so we decided that we would focus our attention on these two items before we worked on developing the actual game. Once this was finished we would be able to create the game and run it almost immediately.  
![](https://s30.postimg.org/oteox93ep/IMG_5524.jpg)
**Ps2 Module**  
![](http://inkubator-teknologi.com/wp-content/uploads/2012/04/Pin-PS2-Keyboard.jpg)  
         The ps2 keyboard will scan the keys until it registers that a key has been pressed.  Once this happens the keyboard will send a "make code" this is the signal showing that a key has been pressed.  The "en" signal will be checked in the module, when that signal is on a count will begin, this is the count for the data received from the keyboard.  If the key is held the keyboard will continue to send the make code until it receives another input or the key is released.  When the key is released the keyboard will send the break code indicating that the key has been released.  The input for the actual key that is being pressed is an 8 bit signal that in our module is 8 bits in the middle of data_buffer.  This signal is then assigned to data_reg and then assigned to result when the module is ready to output the signal.  The result is then assigned to dataout.  
  
**Control Module**  
         In our control module we use a case statement to check the inputs from the ps2 module.  We then use if statements to check for players scoring, tackling, or running out of bounds.  When any of these happen we have to reset the x and y for both players (`rX1`,`rY1`, and `rX2`, `rY2`.)  In the case of scoring we also have to change the score of the scoring player. In all of these cases we also have to change the possession of the ball `rControl1`.  
  
**VGA Control**  
  
![](https://s.blogcdn.com/www.engadget.com/media/2006/11/vga_pinout.jpg  )  
        The Vga monitor is controlled using color values from the rgb pins as well as a vertical and a horizontal sync. The hSync and the vSync are used to determine the resolution of the output screen.  The hSync signal tells the monitor when to begin a new horizontal line.  The vSync does the same thing but in a vertical line.  The R, G, and B signals are what actually determines the colors for each pixel.  Once the hSync and vSync are established and the monitor knows when to begin the next lines (horizontally and vertically,) the main thing left to do by the module is to assign R, G, and B signals so that the monitor knows what colors to set the pixels to.  In our module we needed to have the monitor display a playing field for the users to have some idea of the "football field." This is accomplished in lines 164-177. This section is just assigning the rgb signals to display the field and the black screen around the field.  The next thing that needs to be accomplished is the displaying of the "football players."  We accomplish this in lines 130-155 of the module.  Here we establish not only the players position on the screen but also the changing of the score that is displayed for each player above the field.  In lines 156-163 we address the displaying of the "football" that is used to show which player currently has possession.      
  
  
**Conclusion**  
        If we were to continue developing this game I would say that the first two improvements that I would look to make would be to enable the input keys to held down by both players, and to begin to improve the graphical output.  I think that this would improve the enjoyment of the game considerably.  Once these issues were completed we could start making little improvements such as out of bounds registering on the player and not the ball(as it is in real football.)   


