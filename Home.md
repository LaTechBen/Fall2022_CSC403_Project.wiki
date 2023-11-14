# Welcome to the Fall2022_CSC403_Project

## Summary
This project is a 2-D combat arena where a player fights against monsters and tries to survive. This game was forked from the [[repository](https://github.com/kcherr1/Fall2020_CSC403_Project)]. If you would like to add any features, please make a pull request and a developer will review!

## How to Play
* **Movement Keys**
  * WASD or UP LEFT RIGHT DOWN arrow keys - Basic movement of player
  * I - Opens Inventory
    * U - Uses currently selected item
    * AD or LEFT RIGHT arrow keys - Moves to different items in inventory
  * B - Blocks all damage
  * SPACEBAR - shoots player's projectile in the last movement direction

## Developers
Ben\
Eddy\
Mir\
Sam
## Added Features
* New Main Menu
  * Players are now invited to start, visit settings, and end the game from a main menu.
* Character Selection Menu
  * Playable characters can now be chosen before starting the level.
* New Combat System.
  * Players will now fight enemies by shooting projectiles by pressing [SPACE]. But watch out because the enemies shoot back!
  * Players are now able to block enemy attacks by pressing the [B] key. Be careful to not walk into the enemies without blocking!
* New level UI
  * The UI was revamped from the old boring brick to a nice green grass.
* New level 2
  * A level was added with a new map.
* Music
  * Players are greeted with some nice music when the game is started.
* Settings Page
  * Players can access the settings page from the main menu and the game.
  * Players are able to toggle the sound, peek at the game controls, and various other functions.
* Death Screen
  * When a player dies they will be presented with a death screen with a button to return back to the main menu.
* Intro Cutscene
  * When a user loads into the game the player will view a cutscene, providing a back story and direction for the game.
* Inventory
  * Items found on the ground can be collected and saved to the player's inventory.
  * Items saved to the inventory can be viewed and used to gain an edge over those pesky enemies!
* Boss
  * Fight the BOSS when all enemies are dead!
 
* Bug Fixes:
  * Enemies are now properly disposed off. 
* 

## Documentation
* FrmLevel.cs Additions
  * **tmrArrowMove_Tick**
    * Behavior to determine if player's projectile hits an enemy or wall and updates projectile's position every tick.
  * **tmrCheetoArrowMove_Tick**
    * Behavior to determine if Cheeto's projectile hits a player or wall and updates projectile's position every tick.
  * **tmrPoisonArrowMove_Tick**
    * Behavior to determine if Poison Packet's projectile hits a player or wall and updates projectile's position every tick.
  * **tmrPoisonMove_Tick**
    * Handles updating Poison Packet's health bar UI and future movement
  * **tmrCheetoMove_Tick**
    * Handles updating Cheeto's health bar UI and future movement
  * **ArrowHitAWall**
    * Method that returns a true/false depending if a projectile hits a wall.
  * **ProjHitAEnemy**
    * Method that determines if a projectile hits a player or enemy.
  * **FrmLevel_KeyDown**
    * Ability to use projectile, shield, open inventory, use items and bring up settings.
  * **UpdateHealthBars**
    * Health Bars are updated to reflect the player's/enemey's/boss's current health remaining.
* Class Projectile
  * Variables
    * Boolean **inFlight**- state of the projectile.
    * int **GO_INC**- flight speed of the projectile.
    * int **Damage**- damage of the projectile.
    * Vector2 **Position**- X and Y position of the projectile.
    * Collider **Collider**- X and Y of the projectile's collider.
  * Methods
    * **arrowMove**(string direction)
      * Determine which direction to shoot the player's projectile based upon last pressed movement key.
    * **returnArrow**(Character c)
      * Returns the arrow projectile to the character once it collides with a player, enemy, or wall.
    * **calcDirection**(Vector2 player, Vector2 enemy)
      * Calculates the direction that the enemy's projectile should move based upon the players position.
    * **enemyArrowMove**(Vector2 direction)
      * Updates the position and collider of the enemy's projectile.
* Class Sound
    * Variables
      * SoundPlayer **song** - class variable that represents the provided music.
    * Methods
      * **Play**(UnmanagedMemoryStream music)
        * Starts the provided music track on a loop
      * **Stop**()
        * Stops the song and disposes of the resources

* Settings Related Forms (Edited)
  * InGameSettingsPage.cs
    * Added a button to exit the game.
  * MainSettingsPage.cs
  * InGameControlsPage.cs
  * ControlsPage.cs
  * Each of these forms received a makeover. The buttons, labels, and backgrounds have all been edited to improve visual appeal. 
* DeathScreen.cs (Added)
  * Added a form that contains the desired image for the end of game. Also contained on this page is a return to menu button. 
  ![image](https://github.com/LaTechBen/Fall2022_CSC403_Project/assets/139780145/b9c4c96c-782b-48a1-93da-c518475696cd)

* Intro.cs (Added)
  * A new form has been added to present the cutscene dialog. Also Contained on this form is a button to continue which always the user to progress to 
    the game.
  * 'textTimer1_Tick()' is used to iterate threw a list of lines of texts. This system is connected to a timer to control the rate at which the method 
     shows the text. 

  ![image](https://github.com/LaTechBen/Fall2022_CSC403_Project/assets/139780145/cbdd4034-bd3e-4b86-9f49-db6384932ec9)

* Collider.cs (Edited)
  * Added a flag (isActive) to check if a collider is still active. Then 
    used 'isActive' in a method call 'Deactivate()'. This method was 
    used to disable collision detection to properly dispose of killed 
    enemies. 
  ![image](https://github.com/LaTechBen/Fall2022_CSC403_Project/assets/139780145/af3dfab8-8ea4-46a6-b62d-b8847ab8b565)

* CharacterSelection.cs (Added)
  * Added a new Form to select two playable characters. When a button is pressed, the level constructor loads the appropriate character sprite.

* NextLevel.cs (Added)
  * Added a new Form that redirects player to level 2 or go back to the main menu.

* Level2.cs (Added)
  * Added a new Form that has a new playable map.
* MainMenu.cs (Added)
  * Main menu with a start, settings, and quit buttons.


* Class Inventory
    * Variables
      * List<string> **itemstorage**- saves the names of all items to be stored.
      * Bool **visible**- used to know if the inventory should be showing or not.
      * Const Int **padding**- a set distance between all shown items.
      * Int **selectedItem**- the index of the current item the player can select.
    * Methods
      * **addHealthItem**(Item item)
        * Adds item to the itemStorage list if it currently is not in there.
        * Returns nothing.
      * **removeItem**(Item item)
        * Checks to see if item is in storage and removes it if it is.
        * Returns nothing.
      * **setVisible**(bool visible)
        * Used to change the visibility status of the inventory.
        * Returns nothing.

* Class Item
    * Variables
      * string **NAME**- the name of the item to help with storage.
      * string **itemType**- sets the type of item which is used to determine its use.
      * Vector2 **Position**- the set position of the item on the screen.
      * Collider **Collider**- the collider to be used to know when the item has been collected by the player.
    * Methods
      * **useItem**(Player player)
        * Uses the itemType to determine which use case should be performed.
        * Health items add to player health, while sugar items give player ability to walk through walls for 20 seconds using a thread.
        * Returns nothing.
      * **Countdown**(int timer, Player player)
        * Used in a separate thread to track the time as it counts down until walls are turned on again.
        * Returns nothing.