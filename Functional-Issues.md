# What Works
**In the main game when a session has started, all the game mechanics work fine:**
* Hitting and missing targets. 
* All sound effects are on point. e.g. There is splash sound when there is a miss 

**The menu:**
* The Setup menu is working correctly.
* The player is taken to the correct screens when the Play, Scores and Quit buttons are clicked.

# What Doesn't Work
**Placing ships on the grid in the preparation stage doesn't work all to well as:**
*  The buttons don't really work except for the reset button
*  The coordinates of the mouse mustn't be registering properly as ships don't go where the mouse is clicked  
*  Dragging ships onto the field will only ever move your smallest ship.
*  The 'FPS: (...' text in the bottom right of the screen is chopped off the screen/does not fit onto the screen. 

**The menu:**
* The menu buttons are not shown in the game setup, game play and high score screens.

# Functions and files that may have bugs
* DeploymentController.vb has bugs because that file has the logic for game setup/placing ships on the grid. Problems were discovered in the game setup when the game was run and tested.
* In UltilityFunctions.cs file: 
* * In AddExplosion() function "Splash" argument should be changed to "Explosion".
* * AddAnimation() function is missing explosion code.

# Files that have commented out code that will need to be uncommented and tested
* DeploymentController.vb file in DrawDeployment() function. 
* GameController.vb file in StartGame() and EndGame() functions.
* GameResources.vb file in ShowMessage() function.
* MenuController.vb file in DrawMainMenu(), DrawGameMenu(), DrawSettings() and DrawButtons()
* UtilityFunctions.vb file in DrawCustomField() and EndGame() functions.