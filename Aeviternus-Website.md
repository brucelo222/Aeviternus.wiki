**Functional Requirements**  
_2.Game System Functions_


_Functional Requirement 2.1_ 

**ID:FR1**  
Title: Hero(user)

Desc: The game should have a hero that the player will be able to control.

DEP: None

_Functional Requirement 2.2_

**ID:FR2**   
Title: Movement   

Desc: The game will have a set of controls to control the hero in game. Such as 8 parameters of movement  up,down,left,right,upleft,upright, downleft, and downright using the keyboard. 

DEP: FR1


_Functional Requirement 2.3_

**ID:FR3**   
Title: Fighting   

Desc: The fighting system is based on action battle system. This system is a real time combat system used when the user has direct control over the character. 

DEP: FR1,FR2

_Functional Requirement 2.5_

**ID:FR4**      
Title: Life/Death    

Desc: The game includes a health bar for both hero/enemy. When hp reaches zero the hero/enemy dies. Re-spawning for enemies are scripted in the notes section to determine duration length for the enemy to reappear. When the user is killed, a game over screen is shown and the user is brought back to the title screen. 

DEP: FR1,FR3

_Functional Requirement 2.5_

**ID:FR5**      
Title: Skills    

Desc: Each hero/enemy introduced within the game has it own skill. Each skill is placed with a skill class its associated with, that provide inputs for the character to use. Outputs for the skill are attacking the character. 

DEP: FR1

_Functional Requirement 2.6_

**ID:FR6**      
Title: Enemies   

Desc: Variations of a.i enemies will be placed on the maps that is not a town or safe zone for the hero to fight. Each enemy has its own skill to use against the hero with different attack points.

DEP: FR3,FR5,FR6

_Functional Requirement 2.7_

**ID:FR7**  
Title: New Game  

Desc: When the player selects a New Game on the title screen, the game will start at the beginning of the game.
DEP: None






**3.In-Game Non-Functional Requirements**

_Non-Functional Requirement 3.1_

**ID:NFR8**    

Title: Title Screen    
Desc: When the player first starts the game, it will load up to the title screen of the game. The Title Screen will contain a cursor to select the following: New Game, Load Game, and Option.

DEP: None

_Non-Functional Requirement 3.2_

**ID:NFR9** 

Title: Load Game  
Desc: When the player selects Load Game from the title screen, they will be able to continue their game from their last save point.

DEP: NFR8

_Non-Functional Requirement 3.3_

**ID:NFR10**

Title: Options  
Desc: When the player selects Option from the title screen, the player will be able to change the control configurations and sound volume. 

DEP: NFR9

_Non-Functional Requirement 3.4_ 

**ID:NFR11**    

Title: Menu Screen  
Desc: While playing the game the player is able to open up the menu screen to use items, equip equipment, save the game, change options, and quit the game. 

DEP: NFR9,NFR8







