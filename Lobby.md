
 * The Lobby Class extends BasicGameState since it is a new state of the program.
 * The Lobby handles player connections and makes sure that enough people are connected
 * in order to play the game. The status of the player (ready to play/not ready) is toggled through
 * the lobby
 * Created by TMA.



***

The lobby class of the game. It's one of the 3 states the game can be in, therefore it extends basicgamestate <br />
`public class Lobby extends BasicGameState {}`


The constructor takes a gamestatecommons class, used for transferring between lobby and gameboard, sort of a pseudo database. Servercalls is the call method for the server, players are obviously the players <br />
`public Lobby(GameStateCommons gsc, ServerCalls serverCalls, List<Player> players) {}`

***
//SLICK METHODS <br />    

Slick init <br />
`public void init(GameContainer gc, StateBasedGame sbg) throws SlickException {}`

Slick update <br />
`public void update(GameContainer gc, StateBasedGame sbg, int i) throws SlickException {}`

Slick render <br />
`public void render(GameContainer gc, StateBasedGame sbg, Graphics g) throws SlickException {}`
<br />


***


    /**
     * @param gc      the game container passed through every instance of SLICK2D
     * @param button  - The button that is supposed to be toggled
     * @param list    - the Player
     * @param indexNo - the position of the player within the array
     *                togglePlayerStatus sees if a player in the player class is ready and
     *                toggles the image of the button (ready/not ready) and sets the playerReady
     *                status to the opposite of what it was
     */
<br />
`public void togglePlayerStatus(GameContainer gc, Button button, List<Player> list, int indexNo) {}`

Slick statebasedgame id <br />
`public int getID() {}` <br />

`public void updateLibrary() throws IOException {}`<br />
updates the library. A lot of servercalls to see if the player is ready or not, which role he has, if the game has been started and which is his player ID