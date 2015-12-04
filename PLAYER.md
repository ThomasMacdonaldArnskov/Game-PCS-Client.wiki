The player class, holds most things that are connected to the player
`public class Player extends BasicGame {`

The slick methods
`    public void init(GameContainer gc) throws SlickException {`
    `public void update(GameContainer gc, int i) throws SlickException {`
    `public void render(GameContainer gc, Graphics g) throws SlickException {`

Checks if the player can move to a city, either by neighbor, card or researchstation
`    public boolean checkMovability(City city) {`

`Updates the playerhands with the cards they currently hold`
    public void updateHands(int playerNo) {

Essentially the move function. if Checkmovability is true, he will move
`    public void setPlayerPosition(City city) {`

Display the players currentposition
`    public void displayCurrentLocation(Graphics g) {`

Display the position of the other players
`    public void displayOthersLocation(Graphics g) {`
        `g.drawImage(othersLocation, xPos + 7, yPos - 30);`
    `}`

Adds a card to a players hand
`    public void addCardsToHand(String card) {`

Displays the hand and turns left
`    public void displayHand(GameContainer gc, Graphics g, int playerHandNo) throws SlickException {`
    public void displayTurnsLeft(Graphics g) {

Converts the hand to a string list so it is easier to check values
`    public List<String> convertHandToStringList() {`

Remove cards when curing a disease
`    public void removeCardsForTheCure() {`


    public void setMoveSelected(boolean value) {
        this.moveSelected = value;
    }

Counts that you have enough cards
`    public String countCardsForDisease() {`

You only have 5 turns, spend them wisely
`    public void turnsSpent() {`

Discard a card
`    public void discardCards(GameContainer gc) {`


GETTERS AND SETTERS
`public boolean getOutOfTurns() {`
        `return outOfTurns;`
    `}`

    `public void setOutOfTurns(boolean outOfTurns) {`
        `this.outOfTurns = outOfTurns;`
    `}`

    `public int getTurnsLeft() {`
        `return turnsLeft;`
    `}`

    `public void setTurnsLeft(int turnsLeft) {`
        `this.turnsLeft = turnsLeft;`
    `}`

    `public void removeExtraCards(GameContainer gc) {`
    `}`

    `public int getHandLength() {`
        `return hand.size();`
    `}`

    `public void setMessage(Message message) {`
        `this.message = message;`
    `}`

    `public void setLocationOfOthers(City city) {`
        `this.currentLocation = city;`
    `}`

    `public void setServerCalls(ServerCalls serverCalls) {`
        `this.serverCalls = serverCalls;`
    `}`

    `public void setPlayerNo (int playerNo) {`
        `this.playerNo = playerNo;`
    `}`
`}`

    `public void setCureSelected(boolean value) {`
        `this.cureSelected = value;`
    `}`

    `public boolean getPlayerReady() {`
        `return playerReady;`
    `}`

    `public void setPlayerReady(boolean setPlayerReady) {`
        `this.playerReady = setPlayerReady;`
    `}`

    `public City getPlayerPosition() {`
        `return currentLocation;`
    `}`

    `public List<String> getNeighborCityAsList() {`
        `return Arrays.asList(currentLocation.getNeighborCities());`
    `}`

    `public Roles getRole() {`
        `return role;`
    `}`

    `public void setPlayerID(int playerID) {`
        `this.playerID = playerID;`
    `}`

    `public void setRoleP1(int roleP1) {`
        `this.roleP1 = roleP1;`
    `}`

    `public void setRoleP2(int roleP2) {`
        `this.roleP2 = roleP2;`
    `}`

    `public void setRoleP3(int roleP3) {`
        `this.roleP3 = roleP3;`
    `}`

    `public void setRoleP4(int roleP4) {`
        `this.roleP4 = roleP4;`
    `}`


