The Outbreak_Marker Class extends the BasicGame and utilizes three functions:

` public void init(GameContainer gameContainer) throws SlickException {`

Initializes an image object, used to represent the outbreak rate on the game board.

`public void update(GameContainer gameContainer, int i) throws SlickException {`

Is used to update the position of the marker, whenever the outbreak ratio goes up.

`public void render(GameContainer gameContainer, Graphics graphics) throws SlickException {`

Draws the initialized image on the gameboard at the appropriate coordinates.
