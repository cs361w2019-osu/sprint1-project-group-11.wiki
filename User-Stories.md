### Story 1 (Board.java) ###
* As a creator, I want to be able to exchange interactions in a game of Battleship between two users so that they can place ships and attack each other’s ships.

#### Conversation: ####
* The ships should not be placed on top of each other
* The attacks should not be off the board
* Both players should be able to place 3 ships

#### Confirmation: ####
* On a player’s turn, they will be able to mark the spot they would like to shoot
* If they hit an enemy ship, then it will display a red hitmarker
* If they don’t hit an enemy ship, then it will display a blue miss marker
* If they hit the ship and it was the ship’s last life, then they will be notified they sunk the ship
* If that was the last ship they needed to sink, then they will be notified that they won



***


### Story 2 (Game.java) ###
* As a creator, I want to implement the randCol function in Game.java to return a random number which would associate with a column number, so that another function can take in the number to check.


***


### Story 3 (Game.java) ###
* As a creator, I want to implement the randRow function in Game.java to return a random char which would associate with a row number, so that another function can take in the char to check.


***


### Story 4 (Result.java) ###
* As a creator, I want to be able to determine the result of a move by either player so that I know what happened after the moves.


***


### Story 5 (Ship.java) ###
* As a creator, I want to be able initialize ships and keep track of the squares the ship occupies so that I can later determine whether or not an attack hits a ship.

#### Conversation: ####
* The correct lengths of the ships should be set
* Ships should not be placed on top of each other

#### Confirmation: ####
* Game begins!
* User places ships on empty squares in bounds



