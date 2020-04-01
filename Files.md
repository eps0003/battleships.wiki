# DeploymentController.VB:- 
It controls the player actions during the deployment phase. It also handles user input for the deployment phase of the game. It Involves selecting ships, deploying shapes,changing the direction of the ships to add, randomizing deployment, end then ending deployment.
# DiscoveryController.VB:-
 The battle phase is handled by DiscoveryController. Handles input during discovery phase of the Game.
# EndingGameController.VB:-
The EndingGameController is responsible for managing the interactions at the end of the game. It draws end of the game screen, shows win/Lose state.Handle the input during the end of the game. Any interaction will result in it reading in the highsSwinGame.
# GameController.VB:-
It is responsible for controlling the game, managing user input and displaying current state of the game.
# GameLogic.VB:-
Opens a new graphic window.
# GameResources.VB:-
It is responsible for loading images, fonts, music, sound, game screen, game sound, game music and Resources.
# GameState.VB:-
It represent the state of battleship gameplay. This is used to control the action and view displayed to the player.
# HighScoreController.VB:-
It controls displaying and high score data. Data saved to file.
# MenuController.VB:-
It handles the drawing and user interactions from the menus in the game. These include the main menu, game menu and the settings menu.
# UtilityFunction.VB:-
These includes a number of utility methods for drawing and interaction with the Mouse.
# AIHardPlayer.VB:-
It is a type of player. This AI will know directions of the shapes when it has found 2 ship tiles and will try to destroy that ship. If that ship is not destroyed it will shoot the other way. Ship still not destroyed, then the AI knows it has hit multiple ships. Then will try to destroy all around tiles that have been hit.
# AIMediumPlayer.VB:-
It is a type of player where it will try and destroy a ship if it has found a ship.
# AIOptions.VB:-
The different AI levels.
# AIPlayer.VB:-
This player can only deply ships, it also has the functionality to generate coordinates and shoot at tiles.
# AttackResult.VB:-
It gives result after shot has been made.
# BattleShipGame.VB:-
This controls a big part of game. It will add the two player to the game  and make sure that both player to shoot and swap turns between player. it will also check if players are destroyed.
# Direction.VB:-
It is responsible for directing the ship in the oriented direction.
# ISeaGrid.VB:-
It defines the read only interface of a grid. This allows plyer to see and attack their opponents grid.
# Player.VB:-
Player has its own _PlayerGrid, and can see an _EnemyGrid, it can also check if all ships are deployed and if all ships are destroyed. A Player can also attack. 
# ResultOfAttack.VB:-
It returns the result of attack.
# SeaGrid.VB:-
The SeaGrid is  grid upon which the ships are deployed and it is viewable via ISeaGrid interface as a read only grid. This can be used in conjuncture with the SeaGridAdapter to mask the position of the ships.
# SeaGridAdapter.VB:-
The SeaGridAdapter allows for the change in a sea grid view. Whenever a ship is presented it changes the view into a sea tile instead of a ship tile.
# Ship.VB:-
A Ship has all the details about itself. For example the shipname, size, number of hits taken and the location. Its able to add tiles, remove, hits taken and if its deployed and destroyed.
# ShipName.VB:-
Includes name of all ships in game.
# Tile.VB:-
Tile knows its location on the grid, if it is a ship and if it has been shot before
# TileView.VB:-
The values that are visible for a given tile.