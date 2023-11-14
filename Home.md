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
* New Combat System.
  * Players will now fight enemies by shooting projectiles by pressing [SPACE]. But watch out because the enemies shoot back!
  * Players are now able to block enemy attacks by pressing the [B] key. Be careful to not walk into the enemies without blocking!
* New level UI
  * The UI was revamped from the old boring brick to a nice green grass.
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
 
* Bug Fixes:
  * Enemies are now properly disposed off. 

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
  * **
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

* Settings Related Forms (Added / Edited)
  * InGameSettingsPage.cs
  * MainSettingsPage.cs
  * InGameControlsPage.cs
  * ControlsPage.cs

* DeathScreen.cs (Added)

* Collider.cs (Edited)
  * Added a flag (isActive) to check if a collider is still active. Then 
    used 'isActive' in a method call 'Deactivate()'. This method was 
    used to disable collision detection to properly dispose of killed 
    enemies. ![image](https://github.com/LaTechBen/Fall2022_CSC403_Project/assets/139780145/af3dfab8-8ea4-46a6-b62d-b8847ab8b565)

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