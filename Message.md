Serializable message class for updating the gameboard on the clients in accordance to the server. As such it is the excact same class as the one on the server. Either this worked somewhat or the string calls worked, not both at the same time. Marvelous. Probably gave me an ulcer.

`public class Message implements Serializable{`

`    ArrayList<String> player1 = new ArrayList<String>();`
    `ArrayList<String> player2 = new ArrayList<String>();`
    `ArrayList<String> player3 = new ArrayList<String>();`
    `ArrayList<String> player4 = new ArrayList<String>();`

    String[][] cities = new String[6][48];

The string of players. See communication protocol for more insight. Same on the server
    ArrayList<String> playerDeck = new ArrayList<String>();
    ArrayList<String> playerDiscard = new ArrayList<String>();
    ArrayList<String> infectionDeck = new ArrayList<String>();
    ArrayList<String> infectionDiscard = new ArrayList<String>();

Loose condition, number of cubes left.
`    int blueCubesLeft;`
    `int redCubesLeft;`
    `int yellowCubesLeft;`
    `int blackCubesLeft;`

The state of the outbreakmarkers
    `int outbreakMarker;`
    `int infectionMarker;`

win and loose condition
`    boolean gameWon;`
    `boolean gameLost;`


    Message()
    {

    }

    //------------------------Getters----------------------------------------------

   ` public ArrayList<String> getPlayer1() {`
        `return player1;`
    `}`

    `public ArrayList<String> getPlayer2() {`
        `return player2;`
    `}`

    `public ArrayList<String> getPlayer3() {`
        `return player3;`
    `}`

    `public ArrayList<String> getPlayer4() {`
        `return player4;`
    `}`

    `public String[][] getCities() {`
        `return cities;`
    `}`

    `public ArrayList<String> getPlayerDeck() {`
        `return playerDeck;`
    `}`

    `public ArrayList<String> getPlayerDiscard() {`
        `return playerDiscard;`
    `}`

    `public ArrayList<String> getInfectionDeck() {`
        `return infectionDeck;`
    `}`

    `public ArrayList<String> getInfectionDiscard() {`
        `return infectionDiscard;`
    `}`

    `public int getBlueCubesLeft() {`
        `return blueCubesLeft;`
    `}`

    `public int getRedCubesLeft() {`
        `return redCubesLeft;`
    `}`

    `public int getYellowCubesLeft() {`
        `return yellowCubesLeft;`
    `}`

    `public int getBlackCubesLeft() {`
        `return blackCubesLeft;`
    `}`

    `public int getOutbreakMarker() {`
        `return outbreakMarker;`
    `}`

    `public int getInfectionMarker() {`
        `return infectionMarker;`
    `}`

    `public boolean isGameWon() {`
        `return gameWon;`
    `}`

    `public boolean isGameLost() {`
        `return gameLost;`
    `}`