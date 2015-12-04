Message class structure:

ArrayList<String> player1, player2, player3, player4 structure
* 0: String ID of player
* 1: (Boolean as String) describing if it is the players turn
* 2: String name of the city the player is currently on
* 3-?: name of the card on the players hand.

String[][] cities
* Each city on the board is added to the string array, 
  containing important values
* size of array [6][48]
* [6] is the number of different kinds of information
* [48] si the number of different cities on the gameboard
* [0][i]: string name of the city
* [1][i]: string describing if the city has a research station
* [2][i]: string value of the amount of BLUE cubes on the city
* [3][i]: string value of the amount of YELLOW cubes on the city
* [4][i]: string value of the amount of BLACK cubes on the city
* [5][i]: string value of the amount of RED cubes on the city

ArrayList<String> playerDeck;
* list of card left in the player deck

ArrayList<String> playerDiscard;
* card in the player discard, not relevant in the current stage of the game

ArrayList<String> infectionDeck;
* list of card left in the infection deck

ArrayList<String> infectionDiscard;
* list of card in the infection discard deck

Number of cubes not placed on a city
int blueCubesLeft;
int redCubesLeft;
int yellowCubesLeft;
int blackCubesLeft;

int outbreakMarker;
value of the outbreak marker

int infectionMarker;
value of the infection marker

boolean gameWon;
is the game won boolean

boolean gameLost;
is the game lost boolean 



CLIENT → SERVER

PLACE_RESEARCH_CENTER@city 		
REMOVE_CUBE@color@city			
MAKE_CURE@color					
MOVE_POSITION@cityName@playerID		
DRAW_CARD						
DISCARD_CARD@cityName@playerId		
END_TURN	
GET_PLAYER_ID
			
GET_PLAYER_STATUS@playerId
SET_PLAYER_STATUS@playerID
SET_PLAYER_ROLE@PlayerID
GET_PLAYER_ROLE@PlayerID
GET_ANIMATION_STATUS


SERVER  → CLIENT

GET_PLAYER_ID@PLAYERID
GET_PLAYER_ROLE@PLAYERID@ROLENO
GET_PLAYER_STATUS@boolean@playerID
GET_ANIMATION_STATUS@boolean







						
