**Functions that don’t have any documentation:**

* In GameController.vb file: PlayHitsSequences() and PlayMissSequences() functions. These functions have parameters that will need to be included in the documentation.
* In GameResources.vb  file: 
      * Functions without prameters: ShowLoadingScreen(), PlaySwinGameIntro(), FreeFonts(), FreeImages(), FreeSounds(), FreeMusic() and FreeResources().
      * Functions with parameters that will need to be included in doucmentation: ShowMessage(), EndLoadingScreen(), NewFont(), NewImage(), NewTransparentColourImage(), NewSound() and NewMusic().
* In UtilityFunctions.vb  file: 
      * Functions without prameters: UpdateAnimations(), DrawAnimations() and DrawAnimationSequence().
      * Functions with parameters that will need to be included in doucmentation: AddExplosion(), AddSplash() and AddAnimation().
* In Player.vb file:
      * Functions without ‘returns’: RandomizeDeployment().
      * Functions with ‘returns’ that will need to be included in documentation: IsDestroyed(), Hits() and Score().
* In Ship.vb file: Hit() and IsDestroyed() functions.

**Functions that have incomplete documentation:**
* In HighScoreController.vb file: HandleHighScoreInput() function has ‘summary’ documentation however is missing ‘remarks’.
* In BattleShipsGame.vb file: AddPlayerDeployed() function has ‘summary’ documentation however is missing parameter description.
* In Player.vb file: EnemyGrid(), PlayerGrid() and ReadyToDeploy() functions have ‘summary’ documentation however are missing ‘returns’.
* In SeaGrid.vb file: Item() function has ‘summary’ and parameters documentation however is missing ‘returns’.
* In Ship.vb file: Deployed() function has ‘summary’ documentation however is missing parameter descriptions.
* In Tile.vb file: Shoot() function has ‘summary’ documentation however is missing ‘returns’.

**All other functions have complete documentation that is easy to understand. Included in the current documentation are descriptions for each parameter in a function.**