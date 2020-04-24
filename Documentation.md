## DeploymentController.vbb
* DeploymentController:- The DeploymentController controls the players' actions during the deployment phase.
* HandleDeploymentInput():- Handles user input for the Deployment phase of the game. Involves selecting the ships, deploying ships, changing the direction of the ships to add, randomising deployment, end then ending deployment.
* DoDeployClick():- The user has clicked somewhere on the screen, check if it is a deployment and deploy the current ship if that is the case. If the click is in the grid it deploys to the selected location with the indicated direction.
* DrawDeployment():- Draws the deployment screen showing the field and the ships that the player can deploy.
* GetShipMouseIsOver():- Gets the ship that the mouse is currently over in the selection panel. It returns the selected ship or none.

## DiscoveryController.vb
* DiscoveryController:- The battle phase is handled by the DiscoveryController.
* HandleDiscoveryInput():- Handles input during the discovery phase of the game. It escapes opens the game menu. Clicking the mouse will attack a location.
* DoAttack(): Attack the location that the mouse is over.
* DrawDiscovery():- Draws the game during the attack phase.

## EndingGameController.vb
* EndingGameController:- The EndingGameController is responsible for managing the interactions at the end of a game.
* DrawEndOfGame(): Draw the end of the game screen, shows the win/lose the state.
* HandleEndOfGameInput():- Handle the input at the end of the game. Any interaction will result in it reading in the 
highsSwinGame.

## GameController.vb
* GameController:- The GameController is responsible for controlling the game, managing user input, and displaying the current state of the game.
* CurrentState():- Returns the current state of the game, indicating which screen is currently being used. Its value is the current state. It returns the current state.
* HumanPlayer():- Returns the human player. Its value is the human player. It returns the human player.
* ComputerPlayer(): Returns the computer player. Its value is the computer player. It returns the computer player.
* StartGame():- Starts a new game, and creates an AI player based upon the _aiSetting.
* EndGame():- Stops listening to the old game once a new game is started.
* GridChanged(ByVal sender As Object, ByVal args As EventArgs):- Listens to the game grids for any changes and redraws the screen when the grids change. Parameter "sender" received the grid that changed, parameter "args" not used.
* AttackCompleted(ByVal sender As Object, ByVal result As AttackResult):- Listens for attacks to be completed. Parameter "sender">the game, parameter "result" receive the result of the attack. It also displays a message, plays sound and redraws the screen.
* EndDeployment():- Completes the deployment phase of the game and switches to the battle mode (Discovering state). This adds the players to the game before switching state.
* Attack(ByVal row As Integer, ByVal col As Integer):- Gets the player to attack the indicated row and column. Parameter "row" receives the row to attack, parameter "col" receives the column to attack. It also checks the attack result once the attack is complete.
* AIAttack():- Gets the AI to attack. Checks the attack result once the attack is complete.
* CheckAttackResult(ByVal result As AttackResult):- Checks the results of the attack and switches to ending the Game if the result was game over. Parameter "result" receives the result of the last attack. It also gets the AI to attack if the result switched to the AI player.
* HandleUserInput():- Handles the user SwinGame. Reads key and mouse input and converts these into actions for the game to perform. The actions performed depend upon the state of the game.
* DrawScreen():- Draws the current state of the game to the screen. What is drawn depends upon the state of the game.
* AddNewState(ByVal state As GameState):- Move the game to a new state. The current state is maintained so that it can be returned to. Parameter "state" receives the new game state.
* SwitchState(ByVal newState As GameState):- End the current state and add in the new state. Parameter "newState" receives the new state of the game.
* EndCurrentState(): Ends the current state, returning to the prior state.
* SetDifficulty(ByVal setting As AIOption):- Sets the difficulty for the next level of the game. Parameter "setting" receives the new difficulty level.

## GameController.vb
* GameFont(ByVal font As String):- Gets a Font Loaded in the Resources. Parameter "font" receives Name of Font. It returns the Font Loaded with this Name.
* GameImage(ByVal image As String):- Gets an Image loaded in the Resources. Parameter "image" receives Name of image. It returns the image loaded with this name.
* GameSound(ByVal sound As String):- Gets a sound loaded in the Resources. Parameter "sound" receives Name of sound. It returns the sound with this name.
* GameMusic(ByVal music As String):- Gets a music loaded in the Resources. Parameter "music" receives Name of music. It returns the music with this name.
* LoadResources():- The Resources Class stores all of the Games Media Resources, such as Images, Fonts, Sounds, Music.

## GameState.vb
* ViewingMainMenu:- The player is viewing the main menu.
* ViewingGameMenu:- The player is viewing the game menu.
* ViewingHighScores:- The player is looking at the high scores.
* AlteringSettings:- The player is altering the game settings.
* Deploying: Players are deploying their ships.
* Discovering:- Players are attempting to locate each other's ships.
* EndingGame:- One player has won, showing the victory screen.
* Quitting:- The player has quit. Show ending credits and terminate the game.

## HighScoreController.vb
* HighScoreController:- Controls displaying and collecting high score data. Data is saved to a file.
* Structure Score:- The score structure is used to keep the name and score of the top players together.
* CompareTo(ByVal obj As Object): Allows scores to be compared to facilitate sorting. Parameter "obj" receives the object to compare to. It returns a value that indicates the sort order.
* LoadScores():- Loads the scores from the high scores text file. The format is # of scores NNNSSS Where NNN is the name and SSS is the score.
* SaveScores():- Saves the scores back to the high score text file. The format is # of scores NNNSSS Where NNN is the name and SSS is the score.
* DrawHighScores():- Draws the high scores to the screen.
* HandleHighScoreInput():- Handles the user input on the top score screen.
* ReadHighScore(ByVal value As Integer):- Read the user's name for their highsSwinGame. Parameter "value" receives the player's sSwinGame. This verifies if the score is a highsSwinGame.

## MenuController.vb
* MenuController:- The menu controller handles the drawing and user interactions from the menus in the game. These include the main menu, game menu and the settings menu.
* _menuStructure:- The menu structure for the game. These are the text captions for the menu items.
* HandleMainMenuInput():- Handles the processing of user input when the main menu is showing.
* HandleSetupMenuInput():- Handles the processing of user input when the main menu is showing.
* HandleGameMenuInput():- Handle input in the game menu. A player can return to the game, surrender, or quit entirely.
* HandleMenuInput(ByVal menu As Integer, ByVal level As Integer, ByVal xOffset As Integer):- Handles input for the specified menu. Parameter "menu" receives the identifier of the menu being processed. Parameter "level" receives the vertical level of the menu. Parameter "xOffset" receives the xoffset of the menu. It returns false if a clicked missed the buttons. This can be used to check prior menus.
* DrawMainMenu():- Draws the main menu to the screen.
* DrawGameMenu():- Draws the Game menu to the screen.
* DrawSettings():- Draws the settings menu to the screen. Also shows the main menu.
* DrawButtons(ByVal menu As Integer):- Draw the buttons associated with a top level menu. Parameter "menu" receives the index of the menu to draw.
* DrawButtons(ByVal menu As Integer, ByVal level As Integer, ByVal xOffset As Integer):- Draws the menu at the indicated level. Parameter "menu" receives the the menu to draw. Parameter "level" receives the level (height) of the menu. Parameter "xOffset" receives the offset of the menu. The menu text comes from the _menuStructure field. The level indicates the height of the menu, to enable sub menus. The xOffset repositions the menu horizontally to allow the submenus to be positioned correctly.
* IsMouseOverButton(ByVal button As Integer):- Determined if the mouse is over one of the button in the main menu. * Parameter "button" receives the index of the button to check. It returns true if the mouse is over that button.
(ByVal button As Integer, ByVal level As Integer, ByVal xOffset As Integer): A button has been clicked, perform the associated action. Parameter "menu" receives the menu that has been clicked, parameter "button" receives the index of the button that was clicked.
* PerformMainMenuAction(ByVal button As Integer):- The main menu was clicked, perform the button's action. Parameter "button" receives that the button pressed.
* PerformSetupMenuAction(ByVal button As Integer):- The setup menu was clicked, perform the button's action. Parameter "button" receives that the button pressed.
* PerformGameMenuAction(ByVal button As Integer):- The game menu was clicked, perform the button's action. Parameter "button" receives that the button pressed.

## UtilityFunctions.vb
* UtilityFunctions:- This includes a number of utility methods for drawing and interacting with the Mouse.
* IsMouseInRectangle(ByVal x As Integer, ByVal y As Integer, ByVal w As Integer, ByVal h As Integer):- Determines if the mouse is in a given rectangle. Parameter "x" receives the x location to check. Parameter "y" receives the y location to check. Parameter "w" receives the width to check. Parameter "h" receives the height to check. It returns true if the mouse is in the area checked.
* DrawField(ByVal grid As ISeaGrid, ByVal thePlayer As Player, ByVal showShips As Boolean):- Draws a large field using the grid and the indicated player's ships. Parameter "grid" receives the grid to draw. Parameter "thePlayer" receives the players' ships to show. Parameter "showShips" receives indicates if the ships should be shown.
* DrawSmallField(ByVal grid As ISeaGrid, ByVal thePlayer As Player): Draws a large field using the grid and the indicated player's ships. Parameter "grid" receives the grid to show. Parameter "thePlayer" receives the player to show the ships of.
* DrawCustomField(ByVal grid As ISeaGrid, ByVal thePlayer As Player, ByVal small As Boolean, ByVal showShips As Boolean, ByVal left As Integer, ByVal top As Integer, ByVal width As Integer, ByVal height As Integer, ByVal cellWidth As Integer, ByVal cellHeight As Integer, ByVal cellGap As Integer):- Draws the player's grid and ships. Parameter "grid" receives the grid to show. Parameter "thePlayer" receives the player to show the ships of. Parameter "small" receives true if the small grid is shown. Parameter "showShips" receives true if ships are to be shown. Parameter "left" receives the left side of the grid. Parameter "top" receives the top of the grid. Parameter "width" receives the width of the grid. Parameter "height" receives the height of the grid. Parameter "cellWidth" receives the width of each cell. Parameter "cellHeight" receives the height of each cell. Parameter "cellGap" receives the gap between the cells.
* Message():- The message to display. Its value is the message to display. It returns the message to display.
* DrawMessage():- Draws the message to the screen.
* DrawBackground():- Draws the background for the current state of the game.
Files documentation in ./src/Model folder

## AIHardPlayer.vb
* AIHardPlayer:- AIHardPlayer is a type of player. This AI will know directions of ships when it has found 2 ship tiles and will try to destroy that ship. If that ship is not destroyed it will shoot the other way. Ship still not destroyed, then the AI knows it has hit multiple ships. Then will try to destroy all around tiles that have been hit.
* Target:- Target allows the AI to know more things, for example, the source of a shot target.
* ShotAt():- The target shot at. Its value is the target shot at. It returns the target shot at.
* Source():- The source that added this location as a target. Its value is the source that added this location as a target. It returns the source that added this location as a target.
* SameRow():- If source shot and shoot at shot are on the same row then give a boolean true.
* SameColumn():- If source shot and shoot at shot are in the same column then give a boolean true.
* AIStates:- Private enumerator for AI states. currently, there are two states, the AI can be searching for a ship, or if it has found a ship it will target the same ship.
* Searching:- The AI is searching for its next target.
* TargetingShip:- The AI is trying to target a ship.
* HittingShip:- The AI is locked onto a ship.
* GenerateCoords(ByRef row As Integer, ByRef column As Integer):- GenerateCoords will call upon the right methods to generate the appropriate shooting. Parameter "row" receives the row that will be shot at. Parameter "column" receives the column that will be shot at.
* TargetCoords(ByRef row As Integer, ByRef column As Integer):- SearchCoords will randomly generate shots within the grid as long as its not hit that tile already.
* ProcessShot(ByVal row As Integer, ByVal col As Integer, ByVal result As AttackResult):- ProcessShot is able to process each shot that is made and call the right methods belonging to that shot. For example, if its a miss = do nothing, if it's a hit = process that hit location.
* ProcessDestroy(ByVal row As Integer, ByVal col As Integer, ByVal ship As Ship):- ProcessDetroy is able to process the destroyed ships targets and remove _LastHit targets. It will also call RemoveShotsAround to remove targets that it was going to shoot at.
* RemoveShotsAround(ByVal toRemove As Location):- RemoveShotsAround will remove targets that belong to the destroyed ship by checking if the source of the targets belong to the destroyed ship. If they don't put them on a new stack. Then clear the targets stack and move all the targets that still need to be shot at back onto the targets stack.
* ProcessHit(ByVal row As Integer, ByVal col As Integer):- ProcessHit gets the last hit location coordinates and will ask AddTarget to create targets around that location by calling the method four times each time with a new location around the last hit location. It will then set the state of the AI and if it's not Searching or targetingShip then start ReOrderTargets.
* ReOrderTargets():- ReOrderTargets will optimise the targeting by re-orderin the stack that the targets are in. By putting the most important targets at the top they are the ones that will be shot at first.
* MoveToTopOfStack(ByVal row As Integer, ByVal column As Integer):- MoveToTopOfStack will re-order the stack by checkin the coordinates of each target. If they have the right column or row values it will be moved to the _Match stack else put it on the _NoMatch stack. Then move all the targets from the _NoMatch stack back on the _Targets stack, these will be at the bottom making them less important. The move all the targets from the _Match stack on the _Targets stack, these will be on the top and will there for be shot at first.
* AddTarget(ByVal row As Integer, ByVal column As Integer):- AddTarget will add the targets it will shoot onto a stack.

## AIMediumPlayer.vb
* AIMediumPlayer:- Private enumarator for AI states. currently there are two states, the AI can be searching for a ship, or if it has found a ship it will target the same ship.
* GenerateCoords(ByRef row As Integer, ByRef column As Integer):- GenerateCoordinates should generate random shooting coordinates only when it has not found a ship, or has destroyed a ship and needs new shooting coordinates.
* TargetCoords(ByRef row As Integer, ByRef column As Integer):- TargetCoords is used when a ship has been hit and it will try and destroy this ship.
* SearchCoords(ByRef row As Integer, ByRef column As Integer):- SearchCoords will randomly generate shots within the grid as long as its not hit that tile already.
* ProcessShot(ByVal row As Integer, ByVal col As Integer, ByVal result As AttackResult):- ProcessShot will be called uppon when a ship is found. It will create a stack with targets it will try to hit. These targets will be around the tile that has been hit.
* AddTarget(ByVal row As Integer, ByVal column As Integer):- AddTarget will add the targets it will shoot onto a stack.

## AIOption.vb
* AIOption:- The different AI levels.
* Easy:- Easy, total random shooting.
* Medium:- Medium, marks squares around hits.
* Hard:- As medium, but removes shots once it misses.

## AIPlayer.vb
* AIPlayer:- The AIPlayer is a type of player. It can readomly deploy ships, it also has the functionality to generate coordinates and shoot at tiles.
* Location:- Location can store the location of the last hit made by an AI Player. The use of which determines the difficulty.
* Row():- The row of the shot.
* Column():- The column of the shot.
New(ByVal row As Integer, ByVal column As Integer):- Sets the last hit made to the local variables.
* Operator =(ByVal this As Location, ByVal other As Location):- Check if two locations are equal.
* Operator <>(ByVal this As Location, ByVal other As Location):- Check if two locations are not equal.
* GenerateCoords(ByRef row As Integer, ByRef column As Integer):- Generate a valid row, column to shoot at.
* ProcessShot(row as integer, col as integer, result as AttackResult):- The last shot had the following result. Child classes can use this to prepare for the next shot.
* Attack():- The AI takes its attacks until its go is over.
* Delay():- Wait a short period to simulate the think time.

## AttackResult.vb
* AttackResult:- AttackResult gives the result after a shot has been made.
* Value():- The result of the attack.
* Ship():- The ship, if any, involved in this result.
* Text():- A textual description of the result.
* Row():- The row where the attack occurred.
* Column():- The column where the attack occurred.
* New(ByVal value As ResultOfAttack, ByVal text As String, ByVal row As Integer, ByVal column As Integer):- Set the _Value to the PossibleAttack value.
* New(ByVal value As ResultOfAttack, ByVal ship As Ship, ByVal text As String, ByVal row As Integer, ByVal column As Integer):- Set the _Value to the PossibleAttack value, and the _Ship to the ship.
* ToString():- Displays the textual information about the attack.
BattleShipsGame.vb
* BattleShipsGame:- The BattleShipsGame controls a big part of the game. It will add the two players to the game and make sure that both players ships are all deployed before starting the game. It also allows players to shoot and swap turns between player. It will also check if players are destroyed.
* AttackCompletedHandler(ByVal sender As Object, ByVal result As AttackResult):- The attack delegate type is used to send notifications of the end of an attack by a player or the AI.
* AttackCompleted:- The AttackCompleted event is raised when an attack has completed. This is used by the UI to play sound effects etc.
* Player():- The current player. This value will switch between the two players as they have their attacks.
* AddDeployedPlayer(ByVal p As Player):- AddDeployedPlayer adds both players and will make sure that the AI player deploys all ships.
* CompleteDeployment():- Assigns each player the other's grid as the enemy grid. This allows each player to examine the details visable on the other's sea grid.
* Shoot(ByVal row As Integer, ByVal col As Integer):- Shoot will swap between players and check if a player has been killed. It also allows the current player to hit on the enemygrid.

## Direction.vb
* Direction:- The direction the ship can be oriented.
* LeftRight:- The ship is oriented left/right.
* UpDown: The ship is oriented up/down.

## ISeaGrid.vb
* ISeaGrid:- The ISeaGrid defines the read only interface of a Grid. This allows each player to see and attack their opponents grid.
* Changed:- Indicates that the grid has changed.
* Item(ByVal row As Integer, ByVal column As Integer):- Provides access to the given row/column.
* HitTile(ByVal row As Integer, ByVal col As Integer):- Mark the indicated tile as shot.

## Player.vb
* Player:- Player has its own _PlayerGrid, and can see an _EnemyGrid, it can also check if all ships are deployed and if all ships are detroyed. A Player can also attach.
* Game():- Returns the game that the player is part of.
* Enemy():- Sets the grid of the enemy player.
* EnemyGrid():- The EnemyGrid is a ISeaGrid because you shouldn't be allowed to see the enemies ships.
* PlayerGrid():- The PlayerGrid is just a normal SeaGrid where the players ships can be deployed and seen.
* ReadyToDeploy():- ReadyToDeploy returns true if all ships are deployed.
* Ship(ByVal name As ShipName):- Returns the Player's ship with the given name.
* Shots(): The number of shots the player has made.
* Missed(): Total number of shots that missed.
* GetShipEnumerator():- Makes it possible to enumerate over the ships the player has.
* GetEnumerator():- Makes it possible to enumerate over the ships the player has.
* Attack():- Vitual Attack allows the player to shoot.
* Shoot(ByVal row As Integer, ByVal col As Integer):- Shoot at a given row/column.

## ResultOfAttack.vb
* ResultOfAttack:- The result of attack.
* Hit:- The player hit something.
* Miss:- The player missed.
* Destroyed:- The player destroyed a ship.
* ShotAlready:- That location was already shot.
* GameOver:-The player killed all of the opponents ships.

## SeaGrid.vb
* SeaGrid:- The SeaGrid is the grid upon which the ships are deployed.
* Changed:- The sea grid has changed and should be redrawn.
* Width():- The width of the sea grid.
* Height():- The height of the sea grid.
* ShipsKilled():- ShipsKilled returns the number of ships killed.
* Item(ByVal x As Integer, ByVal y As Integer):- Show the tile view.
* AllDeployed():- AllDeployed checks if all the ships are deployed.
* New(ByVal ships As Dictionary(Of ShipName, Ship)):- SeaGrid constructor, a seagrid has a number of tiles stored in an array.
* MoveShip(ByVal row As Integer, ByVal col As Integer, ByVal ship As ShipName, ByVal direction As Direction):- MoveShips allows for ships to be placed on the seagrid.
* AddShip(ByVal row As Integer, ByVal col As Integer, ByVal direction As Direction, ByVal newShip As Ship):- AddShip add a ship to the SeaGrid.
* HitTile(ByVal row As Integer, ByVal col As Integer):- HitTile hits a tile at a row/col, and whatever tile has been hit, a result will be displayed.

## Ship.vb 
* Ship:- A Ship has all the details about itself. For example the shipname, size, number of hits taken and the location. It's able to add tiles, remove, hits taken and if its deployed and destroyed.
* Name:- The type of ship.
* Size:- The number of cells that this ship occupies.
* Hits():- The number of hits that the ship has taken.
* Row():- The row location of the ship.
* Column():- The column location of the ship.
* Direction():- The direction of the ship.
* New(ByVal ship As ShipName):- Gets the ship size from the enumarator.
* AddTile(ByVal tile As Tile):- Add tile adds the ship tile.
* Remove():- Remove clears the tile back to a sea tile.
* IsDeployed():- IsDeployed returns if the ships is deployed, if its deplyed it has more than 0 tiles.
* Deployed(ByVal direction As Direction, ByVal row As Integer, ByVal col As Integer):- Record that the ship is now deployed.

## ShipName.vb
* ShipName:- The names of all of the ships in the gam.

## Tile.vb
* Tile:- Tile knows its location on the grid, if it is a ship and if it has been shot before.
* Shot():- Indicate if the tile has been shot.
* Row():-  The row of the tile in the grid.
* Column():- The column of the tile in the grid.
* Ship():- Ship allows for a tile to check if there is ship and add a ship to a tile.
* New(ByVal row As Integer, ByVal col As Integer, ByVal ship As Ship):- The tile constructor will know where it is on the grid, and is its a ship.
* ClearShip:- Clearship will remove the ship from the tile.
* View():- View is able to tell the grid what the tile is.
* Shoot():- Shoot allows a tile to be shot at, and if the tile has been hit before it will give an error.

## TileView.vb
* TileView:- The values that are visable for a given tile.
* Sea:- The viewer can see sea. May be masking a ship if viewed via a sea adapter.
* Miss:- The viewer knows that site was attacked but nothing was hit.
* Ship:- The viewer can see a ship at this site.
* Hit:- The viewer knows that the site was attacked and something was hit.

