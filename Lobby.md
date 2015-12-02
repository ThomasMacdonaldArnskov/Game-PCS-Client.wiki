`public class Lobby extends BasicGameState {}`

The lobby class of the game. It's one of the 3 states the game can be in, therefore it extends basicgamestate


`public Lobby(GameStateCommons gsc, ServerCalls serverCalls, List<Player> players) {}`

The constructor takes a gamestatecommons class, used for transferring between lobby and gameboard, sort of a pseudo database. Servercalls is the call method for the server, players are obviously the players
    
`public void init(GameContainer gc, StateBasedGame sbg) throws SlickException {}`
Slick init

`public void update(GameContainer gc, StateBasedGame sbg, int i) throws SlickException {}`
Slick update

`public void render(GameContainer gc, StateBasedGame sbg, Graphics g) throws SlickException {}`
Slick render

`public void togglePlayerStatus(GameContainer gc, Button button, List<Player> list, int indexNo) {}`
Toggles the player status (if he is ready or not) on the server

`public int getID() {}`
Slick statebasedgame id

`public void updateLibrary() throws IOException {}`
updates the library. A lot of servercalls to see if the player is ready or not, which role he has, if the game has been started and which is his player ID