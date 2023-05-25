App05: RPG Game
Game Description
This app will a create a simple 2D game similar to PacMan where the player moves a character around the screen eating, picking up or shooting some item, whilst other actors (objects that also move around) hinder or get in the way of the player's character completing their mission.    

The app can be developed using C# and [MonoGame](https://www.monogame.net/) for any suitable platform such as Mobile Phone, Tablet, Games Console or Desktop using IOS, Android, Windows, Linux, PS4, XBox.  This video [The Best Games Made with MonoGame](https://www.youtube.com/watch?v=0S8pixXWqD0&ab_channel=AskGamedev) is a good introduction to the history of MonoGame.

If you are working on a Mac with IOS please watch the first 7 minutes of [Getting Started with MonoGame using Visual Studio for Mac](https://www.youtube.com/watch?v=Hxo9A0-qcVo&ab_channel=TheDarksideofMonoGame)

[Please watch the following YouTube Video Series over the Easter Break](https://github.com/BNU-CO453/ConsoleApps15/wiki/Introduction-to-MonoGame)     

Take a copy if this wiki page and come back from Easter with a selected game outline including a general description of the game and a list of specific features that match the original user requirements.   

You can start the game from scratch with a new MonogGame project (see the videos for week 9) or take a copy of this       
[App05 MonoGame Template created by Derek and Andrei by clicking on the **Use this Template** Button](https://github.com/BNU-CO453/App05MonoGame) or     
[App05 MonoGame Template for Mac IOS](https://github.com/BNU-CO453/MacApp05Game)      
[Blank MonoGame using OpenGL for Mac and Windows](https://github.com/BNU-CO453/MonoGameOpenGL.git)
   
![zombieSniper](https://github.com/JoysgitHub/ZombieSniper/blob/main/ZombieSniper/Wiki_Images/gamePlay.PNG)
# General Game Requirements
*The student must remove these general features and replace them with a specific game summary and list of proposed specific game features to gain the marks.  The deadline is Week 11*

The game must be based on an Object-Oriented approach using at least three classes and containing the following basic general features.  You can use other languages such as Java or Python.

## Basic Features
1. The player can move a character around the screen to accomplish some objective.
2. Other moving objects/characters will try to stop the player accomplishing their objective.
3. As the player proceeds their score can be increased by certain acts.
4. As the player proceeds their time/health/energy or some other attribute will be decreased by certain acts.
5. There should be graphical setting or background for the game.

## Advanced Features
6. The game contains fixed objects such as walls, trees, rocks.
7. The game should contain collision detection between the player object and other objects
8. Some of the moving characters are animated.
9. The game contains projectiles
10. The game can spawn enemies

## Outstanding Features
11. The game contains sound effects and music
12. The game demonstrates outstanding game play

# Game Analysis & Design
## Game Use Case Diagram 
![ZS](https://github.com/JoysgitHub/ZombieSniper/blob/main/ZombieSniper/Wiki_Images/useCaseDiagram.png)

## Use Case Descriptions 
- In this game the user can use the spacebar to shoot at the zombies and use the mouse to aim.
- When the player shoots a zombie thier score increases by 5 until it reaches 100 and wins.
- If the zombie reaches the player, the player looses a life until it reaches 0 and then they loose.

## Game Class Diagram 
![ZS](https://github.com/JoysgitHub/ZombieSniper/blob/main/ZombieSniper/Wiki_Images/classDiagram.PNG)


# Game Testing
## Zombie Sniper Game
![ZS](https://github.com/JoysgitHub/ZombieSniper/blob/main/ZombieSniper/Wiki_Images/gamePlay.PNG)

# Zombie Sniper
* Joyson Cardoso
* Keegan De souza

## Description
In the gripping game of Zombie Sniper, the fate of humanity hangs in the balance as relentless swarms of the undead descend upon mankind. It is a race against time to halt the spread of zombie virus, and the burden falls upon the shoulders of the fearless hero Marky Mark. Armed with skill and ultimate precision, their objective is clear: shoot down the oncoming group of zombies, achieving victory while skilfully evading their venomous jaws.

## User Requirements
1. The player has 60 Degree directional movement.
1. The player loses a life if the enemy makes contact.
1. The Player's score rises if they shoot an enemy, who is then destroyed.
1. The player has a fixed number of 10 lives.
1. The player wins if the score is increases by one hundred points.
1. A feature of the Background music that the user can manually turn on by "Play Button" and off by "Pause Button" 

## Proposed Development
* IDE: Greenfoot 
* Programming Language: Java
* Game Engine: Greenfoot

## Gameplay Pages 
| Pages | Information| 
|-------|-----------------|
| Main menu Page | | 
|<img src="https://github.com/JoysgitHub/ZombieSniper/blob/main/ZombieSniper/Wiki_Images/mainMenu.PNG" width="950" height="350"/>|fig.1 displays the primary menu page. This page would show at the beginning of each game and would have two functional buttons: "Start" and "tutorial.".|
| Tutorial Page | | 
|<img src="https://github.com/JoysgitHub/ZombieSniper/blob/main/ZombieSniper/Wiki_Images/Tutorial.PNG" width="950" height="350"/>|fig.2 A button on the main menu page would need to be pressed at the start of each game to access the tutorial page for Zombie Sniper. The basic rules of the game would be in it.|
| Main world Page | | 
|<img src="https://github.com/JoysgitHub/ZombieSniper/blob/main/ZombieSniper/Wiki_Images/gamePlay.PNG" width="950" height="350"/>|fig.3 The home page for the entire world the start button at the main menu would trigger the appearance of this page, which also contained two Counter displays. The antagonist and the hero sprites would initiate events that would cause the lives counter display and the score counter display to be activated (protagonist).|
| Win Page | | 
|<img src="https://github.com/JoysgitHub/ZombieSniper/blob/main/ZombieSniper/Wiki_Images/winWorld.PNG" width="950" height="350"/>|fig.4 The "Restart button" and the "Quit button" are the two primary working buttons on the "Win page," which is displayed when the player has defeated all opponents and won the game.|
| Lose Page | | 
|<img src="https://github.com/JoysgitHub/ZombieSniper/blob/main/ZombieSniper/Wiki_Images/looseWorld.PNG" width="950" height="350"/>|fig.5 This page displays the "Lose" page, which is displayed after a player dies at the hands of an enemy and results in the player losing the game. This page also has the "Restart" and "Quit" buttons.|
<br/>

## Gameplay Sprites 
| Sprites| |Information| 
|-------|-------|-----------------|
| Enemy sprite |  | | 
| <img src="https://github.com/JoysgitHub/ZombieSniper/blob/main/ZombieSniper/Wiki_Images/Zombie01.png" width="300" height="150"/>| |fig.1 Shows the enemy sprite the antagonist of this gameplay which would be used to Kill the hero in battle.|
| Hero sprite | Hero Bullet | | 
| <img src="https://github.com/JoysgitHub/ZombieSniper/blob/main/ZombieSniper/Wiki_Images/hero.png" width="300" height="150"/>| <img src="https://github.com/JoysgitHub/ZombieSniper/blob/main/ZombieSniper/Wiki_Images/Bullet.png" width="250" height="150"/> |fig.2 Shows the hero sprite the protagonist of this gameplay and hero bullet which would be used to destroy the enemies in battle.|
| Play button | Pause button | | 
| <img src="https://github.com/JoysgitHub/ZombieSniper/blob/main/ZombieSniper/Wiki_Images/Play.png" width="300" height="150"/>| <img src="https://github.com/JoysgitHub/ZombieSniper/blob/main/ZombieSniper/Wiki_Images/Pause.png" width="250" height="150"/> |fig.3 This sprite demonstrate the Background Music  play and pause Buttons.|

### Black Box Tests on Game Play

| Test | Data  | Expected Result | Actual Result | Comment |
|-------|-------|-----------------|---------------|---------|
| Pressing "space"| "space" pressed | Player sprite shoots a bullet| Player sprite shot a bullet | ok |
| Moving the mouse on screen to aim|Move the mouse| Moving the mouse on screen changes which way the hero faces | Moving the mouse on screen changes which way the hero faces | ok |

    

### Black Box Tests on Buttons

| Test | Data  | Expected Result | Actual Result | Comment |
|-------|-------|-----------------|---------------|---------|
| Pressing The "Start button"|"Start Button" pressed |When "Start button" is pressed the game should load and be playable. | The "Start button" when pressed loaded the game and was playable. | ok |
| Pressing The "Tutorial button"|"Tutorial Button" pressed |When "Tutorial button" is pressed the Tutorial page should load and Gameplay instruction should be available to view. | The "Tutorial button" when pressed loaded the Tutorial page and the Gameplay instruction was available to view. | ok |
| Pressing The "Back button"|"Back Button" pressed |When "Back button" is pressed the user is taken to the main menu from the tutorial page. | The "Back button" when pressed took the user back to the main menu page from the tutorial page. | ok |
| Pressing The "Exit button"|"Exit Button" pressed |When "Exit button" is pressed the user exits the game. | The "Exit button" when pressed made the user exit the game. | ok |
| Pressing The "Restart button"|"Restart Button" pressed |When "Restart button" is pressed the game should load and be playable. | The "Restart button" when pressed loaded the game and was playable. | ok |

### Black Box Tests on Counters
| Test | Data  | Expected Result | Actual Result | Comment |
|-------|-------|-----------------|---------------|---------|
| When game starts counter loads with lives and collectable |When game starts counter loads with lives and collectable |When game starts lives counter loads by 10 and collectable counter loads by 0. |When game started the lives counter loaded as 10 and collectable counter loaded as 0.| ok |
| When Zombie makes contact with Hero lives deducts | Zombie makes contact|When When Zombie makes contact, hero life goes down by 1 |When When Zombie makes contact, hero life goes down by 1 | ok |
| When Hero shoots bullets zombie gets destroyed and hero score goes up by 5|Shoot Zombie | counter should increase by 5 points, Zombie Destroyed |counter should increase by 5 points, Zombie Destroyed | ok |


## Evaluation
limitations or useful extensions that could be added to the application.


- One of the improvements could be adding more levels, this will extend the time the player spends playing our game.
- Add enemies with increasing level of difficulty. e.g., Boss Enemy.
- Create more obstacles to increase difficulty of the game.
- Add collectables like coins and health regenerators to extend the gameplay and make it more interesting for the player.
- A feature that could be added is, allowing the player to choose their own sprite from a range of sprites for the main character from a selection screen.
- Another feature that could be implemented is a screen that shows the player their top score or top scores of everyone.