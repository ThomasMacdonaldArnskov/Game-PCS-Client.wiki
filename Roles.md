The roles class. The class just hold pictures of the different roles in an array    

/**
    *   roleImg stores the different graphical elements that display the players role, indexNo is used for access
    *            Index 0: Medic
    *            Index 1: Dispatcher
    *            Index 2: Quarantine Specialist
    *            Index 3: Contingency Planner
    *            Index 4: Researcher
    *            Index 5: Scientist
    *           Index 6: OperationsExpert
    */


    //SLICK2D METHODS
`    @Override`
    `public void init(GameContainer gameContainer) throws SlickException {`
            `for (int i = 0; i < roleImg.length; i++) {`
                `roleImg[i] = new Image("assets/roles/" + i + ".png");`
            `}`
    `}`

    `@Override`
    `public void update(GameContainer gameContainer, int i) throws SlickException {`

    `}`

    `@Override`
    `public void render(GameContainer gameContainer, Graphics g) throws SlickException {`
        `g.drawImage(roleImg[indexNo], 43, 535);`


    `}`


Getter and setter
`    public void setIndexNo(int index) { this.indexNo = index; }`

    `public int getRoleNumber () {`
        `return indexNo;`
    `}`
