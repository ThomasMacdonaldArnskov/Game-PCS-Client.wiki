The InfectionMarker Class extends the BasicGame and utilizes the three functions:

` @Override`
    `public void init(GameContainer gameContainer) throws SlickException {`

    Initializes an image object, used to represent the infection rate in on the game board.

` @Override`
    `public void update(GameContainer gameContainer, int i) throws SlickException {`

    Is used to update the position of the marker, whenever the infection rate goes up.

  `@Override`
    `public void render(GameContainer gameContainer, Graphics graphics) throws SlickException {`

    Draws the initialized image on the gameboard at the appropriate coordinates.
