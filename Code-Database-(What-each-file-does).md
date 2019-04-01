# DeploymentController.vb
## HandleDeploymentInput
Handles the user input for the Deployment Phase of the game.
Involves selecting the ships, deploying ships, changing the direction of ships to add, randomising deployment, ending deployment.
## DoDeployClick
The user has clicked somewhere on the screen, check if it is a deployment and deploy the current ship if so.
If the click is in the grid, it deploys to the selected location with the indicated direction.
## DrawDeployment
Draws the deployment screen, showing the field and the ships that the player can deploy.
## GetShipMouseIsOver
Gets the ship that the mouse is currently over in the selection panel

# DiscorveryController.vb
This file contains code that handles the battle phase.
## HandleDiscorveryInput
Handles input during the discovery phase of the game.
Escape opens the game menu. Clicking the mouse will attack a location.
## DoAttack
Attack the location that the mouse is hovering over.
## DrawDiscovery
Draws the game during the attack phase.

# EndingGameController.vb
Responsible for managing the interactoins at the end of a game.
## DrawEndOfGame
Draw the end of the game screen, shows the win/lose state.
## HandleEndOfGameInput
Handles the input during the end of the game. Any interaction will result in it reading the highsSwinGame.

# GameController.vb
Responsible for controlling the game, managing user input and displaying the current state of the game.
## CurrentState
## Human Player
## 

# GameLogic.vb


# GameResources.vb


# GamesState.vb


# HighScoreController.vb


# MenuController.vb
# UtilityFunctions.vb