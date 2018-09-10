* DeploymentController.vb has bugs because that file has the logic for game setup/placing ships on the grid. Problems were discovered in the game setup when the game was run and tested.
* In UltilityFunctions.cs file: 
* * In AddExplosion() function "Splash" argument should be changed to "Explosion".
* * AddAnimation() function is missing explosion code.

**Files that have commented out code that will need to be uncommented and tested:**
* DeploymentController.vb file in DrawDeployment() function. 
* GameController.vb file in StartGame() and EndGame() functions.
* GameResources.vb file in ShowMessage() function.
* MenuController.vb file in DrawMainMenu(), DrawGameMenu(), DrawSettings() and DrawButtons()
* UtilityFunctions.vb file in DrawCustomField() and EndGame() functions.
