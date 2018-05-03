Welcome to the Aeviternus Game wiki!

**Aeviternu Game**

**1. Introduction**  
Here you will see our wiki page which includes our overview of our project such as core features, add-on features, and requirements. You will also see our plot of our game as will as a scope description.

**1.1 Purpose**  
The purpose of this wiki page is to give a detailed description of our requirements for our game Aeviternus. As you navigate through our wiki you will gain a better understanding of our game as will as the plot of our game.  

**1.2 Scope**  
Aeviternus is a 2-D action role playing game, that is similar to classic games such as Secret of Mana and The Legend of Zelda. You will be playing as the Hero and venture out into the world of Vastumia.


**Plot:**  
A hero awakens in the world of Vastumia. Having no former memory of his past, he is but one of many "Calyx" that has been brought to Vastumia from another world. In order to free the world from Tian and his minions, the hero must fulfill a legend that has been past down in Vastumia: a "Hero of Hope" will rise from the "Calyx" and restore peace to Vastumia, but is there something more hidden behind the scenes in Vastumia, what is this Law of Vastumia? 


**Core features:**

ABS(action battle system)  
BGM and SFX  

/////////////////////////////////////////////////////////////////////////////////////////////

**Incoming New Features for 152**
* Game Website using Django Framework
* Basic Storyline 
* Basic fetch quests
* Enhancing some maps
* Map populated with enemies
* Skill usage for enemies
* Enemy Sprites
* Map connection between the maps
* Revamped Menu Screen (coded)
* EXP Curve


////////////////////////////////////////////////////////////////////////////////////////////


**Basic Ai**
* -Enemy aggro
* -Enemy skills and attack 
* -Enemy drop lists
*  -Exp and money drop rate

**2D maps and dungeons**
* maps and dungeons populated with monsters with (basic ai)
* puzzles and treasure loot


**Add On Features:**
* Character customization  
* Class changes
* Stat Points
Skill system
 * -Learn skills and equip them
Story/lore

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







