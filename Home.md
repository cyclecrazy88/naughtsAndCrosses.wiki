# Design Notes for Naughts and Crosses

The game of Naughts and crosses is a simplistic example of the game with a PHP server for most of the calculations (including a computer player) and a simply HTML, CSS, JavaScript interface to support the player.

# Permissions
To run this application it needs read/write permissions to its local directory in order to be able to create a directory mkdir ('./gameData') and to be able to write files '.json' files within the directory.

## PHP Server.
* Control of the ‘game’ is centrally controlled by a text file in the directory ‘gameData’.
* Each game has it’s own ‘name’, which allows the server to control the game and be persistant with regards to it’s name.
A computer player will randomly select an item for each possible move.
## WebBrowser Interface
* Simple pictures are provided to create a simple interface for the user with the naughts and crosses game interface.
* A simple look up is made in the browser to display a message to the user and indicate if a game has been completed or not. Once completed, a message is displayed to inform the user.
* Each image is clickable and will send request to the server to deduce if the next requested move can be made. * The result is then automatically updated on the screen with for the user to see.

## Summary Details
* In the folder 'gameData' is a number of JSON files. 
* An average for the player result (counters played) per use is displayed.
* Calculations for individual games are visible, each game as an index representing it's game number.

### Image of the completed game.
![Preview Image for Game](https://github.com/cyclecrazy88/naughtsAndCrosses/blob/master/Preview.png)

### Image of computed game with running preview.
![Noughts and Crosses Game - With Game Summary](https://github.com/cyclecrazy88/naughtsAndCrosses/blob/master/previewView.png)
