`public class ServerCalls extends Thread {` <br />
Class that should handle the calls to the server. Outputs strings and gets strings back, all very straight foward. Not so much when using Java Serializable however.

    `GameStateCommons gsc;`
    `private static Socket socket = GameClient.socket;`
    `private static PrintWriter out = GameClient.out;`

    `public ServerCalls(GameStateCommons gsc) {`
        `this.gsc = gsc;`
    `}` <br />
The game state commons which stores variables between states, the socket and the printwriter is all created in the GameClient class and passed down through the system. Socket and printwriter as Static calls and gamestatecommons as an argument

    /**
     * Assign the player with an ID so that we always can find his position within an ArrayList of Players
     * @throws IOException
     */
`    public void getPlayerID() throws IOException {`
        `out.println("GET_PLAYER_ID");`
        `out.flush();`
    `}`

    /**
     * @param index sets the GET function to the specific player ID
     * @return the current status of the player (if he is ready or not)
     * @throws IOException
     */
`    public void getPlayerStatusOnServer(int index) throws IOException {`

        `out.println("GET_PLAYER_STATUS@" + index);`
        `out.flush();`
    `}`

    /**
     * @param playerList arraylist of the players
     * @param playerIdNo the ID of the specific player using that specific client
     *                   Sets the status of the player on the server (if he is ready to play or not)
     */
`    public void setPlayerStatusOnServer(List<Player> playerList, int playerIdNo) {`

        `boolean curPlayStatus;`
        `curPlayStatus = playerList.get(playerIdNo).getPlayerReady();`
        `out.println("SET_PLAYER_STATUS@" + curPlayStatus + "@" + playerIdNo);`
        `out.flush();`
    `}`


Set the playerrole on the server
`    public void setPlayerRole(int playerNo) {`

        `out.println("SET_PLAYER_ROLE@" + playerNo);`
        `out.flush();`

    `}`

get the returned playerrole for the specific player
`    public void getPlayerRole(int playerNo) throws IOException {`

        `out.println("GET_PLAYER_ROLE@" + playerNo);`
        `out.flush();`
    `}`

Gets animation status of the counter in the lobby so that everyone enters the boardgame when the button is clicked
`    public void getAnimationStatus() throws IOException {`

        `out.println("GET_ANIMATION_STATUS");`
        `out.flush();`
    `}`

Sets the animation status to true from the client which presses it first
 `   public void setAnimationStatusTrue() {`

        `out.println("SET_ANIMATION_TRUE");`
        `out.flush();`
    `}`


Places research center on the current city you are in
`    public void placeResearchStation(String city) {`
        `out.println("PLACE_RESEARCH_CENTER@"+city);`
        `out.flush();`
    `}`

draws a card 
`    public void drawCard() {`
        `out.println("DRAW_CARD");`
        `out.flush();`
    `}`

removes cubes from the city you are in
`    public void removeCube(String color, String city) {`
        `out.println("REMOVE_CUBE@0"+color+"@"+city);`
        `out.flush();`
    `}`

move position to the city selected
`    public void movePosition(String cityname, int playerNo) {`
        `out.println("MOVE_POSITION@"+cityname+"@"+playerNo);`
        `out.flush();`
    `}`

discard cards
`    public void discardCard(String card, int playerNo) {`
        `out.println("DISCARD_CARD@"+card+"@"+playerNo);`
        `out.flush();`
    `}`

develop a cure
`    public void makeCure(String color) {`
        `out.println("MAKE_CURE@"+color);`
        `out.flush();`
    `}`

the run function which listens for input on the socket
`    public void run() {`