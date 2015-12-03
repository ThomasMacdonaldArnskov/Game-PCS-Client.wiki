The GameBoard Class extends BasicGameState. The class is used for initiating objects from many of the other classes and getting them visually displayed on the game board. As such the class includes a lot of repetitive coding for drawing the game board, the cities, cubes, players and research stations on the whole.

Objects from the city class, the button class, the outbreak and infection marker class and an action menu, as well as various images are all instantiated in the 'init' phase.
The cities are stored in a city array, a city object is thus identified by its number in said array. [0] is for example Atlanta:

`cities = new City[48];`
        `cities[0] = new City("pandemic", "atlanta", 230, 300, new String[]{"miami", "washington", "chicago"}, 0);`

The player's turn is also partially handled in the gameBoard class, which sets the conditions for reaching the end of a player's turn. After 4 actions, the drawcard phase is started. 2 cards are drawn, f the player has more than 7 cards on his hand the discard cards phase is started and he must click on the cards he wants to discard until he has 7 cards. If the player's hand hold 7 cards or less after the drawcard and discard card phase, the player reaches the end of his turn.

 `endTurn = actionMenu.getEndTurn();`
        `if (endTurn && players.get(playerNo).getHandLength() > 7 ) {`
            `if (playerNo == 0)`
                `showHand1 = true;`
            `else if (playerNo == 1)`
                `showHand2 = true;`
            `else if (playerNo == 2)`
                `showHand3 = true;`
            `else`
                `showHand4 = true;`

            `players.get(playerNo).discardCards(gc);`
        `} else if(endTurn && players.get(playerNo).getHandLength() <= 7) {`
            `endTheTurn.setActive(true);`
            `if (endTheTurn.clickWithin(gc)) {`
                `System.out.println("TUREN ER FORBI!");`
            `}`

        `}`

`outOfTurns = players.get(playerNo).getOutOfTurns();`
        `actionMenu.setPlayerOutTurns(outOfTurns);`


The GameBoard's update, updates the outbreak marker, the infection marker and the hands of all players. This means that the count for the markers goes up, as they are meant to and that players can inspect each others hands to enable teamwork.

 `infectionMarker.update(gc, i);`
        `outbreakMarker.update(gc, i);`
        `actionMenu.update(gc, i);`

        `if (player1Hand.clickWithin(gc)) {`
            `showHand1 = !showHand1;`
        `}`

The GameBoard's render function is used to display the many elements. The code below renders the actions accesible from the action menu. Move, remove cube and place research station

 ` for (int i = 0; i < cities.length; i++) {`
            `if (((players.get(playerNo).getNeighborCityAsList().contains(cities[i].getCityName())) && actionMenu.getIsMoveActive())`
                    `|| ((players.get(playerNo).getPlayerPosition().isHasResearchSt() && cities[i].isHasResearchSt()) && actionMenu.getIsMoveActive())`
                    `|| ((players.get(playerNo).convertHandToStringList().contains(cities[i].getCityName())) && actionMenu.getIsMoveActive()) // TEST RIGHT NOW`
                    `|| cities[i].getCityName().equals(players.get(playerNo).getPlayerPosition().getCityName()) && actionMenu.getIsRemoveCubeActive()`
                    `|| cities[i].getCityName().equals(players.get(playerNo).getPlayerPosition().getCityName()) && !cities[i].isHasResearchSt() && actionMenu.getIsResearchSActive())`

            `{`
                `cities[i].activeAction(true);`
                `cities[i].render(gc, g);`
            `} else {`
                `cities[i].activeAction(false);`
                `cities[i].render(gc, g);`
            `}`
        `}`

It also displays the location of the players:

 `if (playerNo != 0)`
            `players.get(0).displayOthersLocation(g);`
        `if (playerNo != 1)`
            `players.get(1).displayOthersLocation(g);`
        `if (playerNo != 2)`
            `players.get(1).displayOthersLocation(g);`
        `if (playerNo != 3)`
            `players.get(1).displayOthersLocation(g);`


        `//DISPLAY THE LOCATION OF YOU WITH A LITTLE ORANGE FLAG`
        `players.get(playerNo).displayCurrentLocation(g);`


It displays confirm menus when creating cures:

`boolean isCureSelected = actionMenu.getIsCureActive();`

        `if (isCureSelected && (players.get(playerNo).countCardsForDisease().equals("cureblue") || (players.get(playerNo).countCardsForDisease().equals("cureyellow") || players.get(playerNo).countCardsForDisease().equals("cureblack") || players.get(playerNo).countCardsForDisease().equals("curered")))) {`
            `g.drawImage(confirmMenu, 446, 307);`
            `yes.render(gc, g);`
            `no.render(gc, g);`
        `} else if (isCureSelected) {`
            `g.drawImage(actionNotAvailable, 316, 311);`
        `}`


It draws the players' hands:

`if (showHand1) {`
            `players.get(0).displayHand(gc, g, 0);`
        `}`
        `if (showHand2) {`
            `players.get(1).displayHand(gc, g, 1);`
        `}`
        `if (showHand3) {`
            `players.get(2).displayHand(gc, g, 2);`
        `}`
        `if (showHand4) {`
            `players.get(3).displayHand(gc, g, 3);`
        `}`

It displays obtained cures:

`if (blueCure)`
            `g.drawImage(blueCureImg, 27, 698);`
        `if (yellowCure)`
            `g.drawImage(yellowCureImg, 72, 697);`
        `if (blackCure)`
            `g.drawImage(blackCureImg, 117, 698);`
        `if (redCure)`
            `g.drawImage(redCureImg, 162, 697);`

        `if (endTurn && players.get(playerNo).getHandLength() <= 7) {`
            `endTheTurn.render(gc, g);`
        `}`


    `}`

The following function updates the information it receives from the GameStateCommons Class:

`public void updateLibrary() {`

        `playerNo = gsc.getPlayerNo();`
        `roleNo = gsc.getPlayers().get(playerNo).getRole().getRoleNumber();`

        `player1Hand.setPicIndexNo(gsc.getPlayers().get(0).getRole().getRoleNumber() + 12);`
        `player2Hand.setPicIndexNo(gsc.getPlayers().get(1).getRole().getRoleNumber() + 12);`
        `player3Hand.setPicIndexNo(gsc.getPlayers().get(2).getRole().getRoleNumber() + 12);`
        `player4Hand.setPicIndexNo(gsc.getPlayers().get(3).getRole().getRoleNumber() + 12);`

        `players.get(0).setRoleP1(gsc.getPlayers().get(0).getRole().getRoleNumber());`
        `players.get(1).setRoleP2(gsc.getPlayers().get(1).getRole().getRoleNumber());`
        `players.get(2).setRoleP3(gsc.getPlayers().get(2).getRole().getRoleNumber());`
        `players.get(3).setRoleP4(gsc.getPlayers().get(3).getRole().getRoleNumber());`


Lastly the GameBoard class holds the actual functions that move the player, remove cubes, place research stations and make cures and how they work as buttons.   

`public void moveAction() {`
        `boolean move = actionMenu.getIsMoveActive();`
        `for (int i = 0; i < cities.length; i++) {`
            `if (move) {`
                `cities[i].setMoveButtonSelected(true);`
                `players.get(playerNo).setMoveSelected(true);`
            `} else {`
                `cities[i].setMoveButtonSelected(false);`
                `players.get(playerNo).setMoveSelected(false);`
            `}`
        `}`

    `}`

    `public void move(GameContainer gc) {`
        `//MOVE PLAYER`
        `if (actionMenu.getIsMoveActive()) {`
            `for (int i = 0; i < cities.length; i++) {`
                `if (cities[i].getButton().clickWithin(gc)) {`
                    `players.get(playerNo).setPlayerPosition(cities[i]);`
                    `players.get(playerNo).turnsSpent();`
                `}`
            `}`
        `}`
    `}`

    `public void removeCubeAction() {`
        `boolean removeCube = actionMenu.getIsRemoveCubeActive();`
        `for (int i = 0; i < cities.length; i++) {`
            `if (removeCube) {`
                `cities[i].setRemoveCubeButtonSelected(true);`
            `} else {`
                `cities[i].setRemoveCubeButtonSelected(false);`
            `}`
        `}`
    `}`

    `//REMOVE CUBE`
    `public void removeCube(GameContainer gc) {`
        `if (actionMenu.getIsRemoveCubeActive()) {`
            `for (int i = 0; i < cities.length; i++) {`
                `if (cities[i].getButton().clickWithin(gc)) {`
                    `cities[i].removeCube(players, playerNo);`
                    `players.get(playerNo).turnsSpent();`
                `}`
            `}`
        `}`
    `}`

    `public void placeResearchStationAction() {`
        `boolean placeResearchStation = actionMenu.getIsResearchSActive();`
        `for (int i = 0; i < cities.length; i++) {`
            `if (placeResearchStation) {`
                `cities[i].setPlaceResearchStationSelected(true);`
            `} else {`
                `cities[i].setPlaceResearchStationSelected(false);`
            `}`
        `}`

    `}`

    `//PLACE RESEARCH STATION`
    `public void placeResearchStation(GameContainer gc) {`

        `if (actionMenu.getIsResearchSActive()) {`
            `for (int i = 0; i < cities.length; i++) {`
                `if (cities[i].getButton().clickWithin(gc) && noOfResearchStationsLeft > 0) {`
                    `cities[i].placeResearchStation(players, playerNo);`
                    `noOfResearchStationsLeft -= 1;`
                    `players.get(playerNo).turnsSpent();`
                `}`
            `}`
        `}`
    `}`

    `public void makeCure(GameContainer gc) {`
        `boolean makeCure = actionMenu.getIsCureActive();`

        `for (int i = 0; i < cities.length; i++) {`
            `if (makeCure && yes.clickWithin(gc)) {`
                `actionMenu.setCureActive(false);`
                `actionMenu.setEventCardActive(false);`
                `actionMenu.setMoveActive(false);`
                `actionMenu.setRemoveCubeActive(false);`
                `actionMenu.setShareActive(false);`
                `actionMenu.setResearchSActive(false);`
                `players.get(playerNo).setCureSelected(true);`
                `if (players.get(playerNo).countCardsForDisease().equals("cureblue")) {`
                    `players.get(playerNo).removeCardsForTheCure();`
                    `players.get(playerNo).turnsSpent();`
                    `blueCure = true;`
                `}`
                `if (players.get(playerNo).countCardsForDisease().equals("cureyellow")) {`
                    `players.get(playerNo).removeCardsForTheCure();`
                    `players.get(playerNo).turnsSpent();`
                    `yellowCure = true;`
                `}`
                `if (players.get(playerNo).countCardsForDisease().equals("cureblack")) {`
                    `players.get(playerNo).removeCardsForTheCure();`
                    `players.get(playerNo).turnsSpent();`
                    `blackCure = true;`
                `}`
                `if (players.get(playerNo).countCardsForDisease().equals("curered")) {`
                    `players.get(playerNo).removeCardsForTheCure();`
                    `players.get(playerNo).turnsSpent();`
                    `redCure = true;`
                `}`
            `} else {`
                `players.get(playerNo).setCureSelected(false);`
            `}`
            `if (no.clickWithin(gc)) {`
                `actionMenu.setCureActive(false);`
                `actionMenu.setEventCardActive(false);`
                `actionMenu.setMoveActive(false);`
                `actionMenu.setRemoveCubeActive(false);`
                `actionMenu.setShareActive(false);`
                `actionMenu.setResearchSActive(false);`
            `}`
        `}`
    `}`

 
