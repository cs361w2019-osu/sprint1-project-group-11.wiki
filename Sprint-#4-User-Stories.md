### Feature 1: Submarine ### 

#### Card:
* As a user, I want a ship called "submarine", so that the game has one more feature/ship.

#### Conversation:
* The submarine has 5 squares making the ship
* The submarine's captain's quarters is the very rightmost square
* The submarine can be placed on surface level or on a level below the surface

#### Confirmation:
* The user places down a submarine
* The submarine is in the below surface level
* The submarine can't be hit by normal bombs


------------------------------------------------------------
### Feature 2: Space Laser ### 

#### Card: 
* As a user, I want the weapon space laser to be able to hit submarines, so that I can effectively hit the enemy submarine under the surface level.

#### Conversation: 
* One enemy ship must be sunk
* These become the normal attack after unlocked
* The space laser hits the surface square along with second level square

#### Confirmation: 
* The user just sunk one of the enemy's ships
* The user now has the space laser as normal weapon which allows user to hit submarine
* The user attacks an enemy square and hits the submarine in the second level



------------------------------------------------------------
### Feature 3: Move fleet ### 

#### Card: 
* As a user, I want the ability to move my ships one square in any direction, so that I can change my ship formation on the board.

#### Conversation: 
* Two enemy ships must be sunk
* A maximum of two fleet movements are allowed in one game
* Ships can't move off the board
* Ships can't overlap one another
* Doesn't tell enemy player (their hit spots don't change)

#### Confirmation: 
* The user just sunk the second enemy ship
* The user calls Move Fleet command to the north/up
* All the user ship move one spot north/up if applicable