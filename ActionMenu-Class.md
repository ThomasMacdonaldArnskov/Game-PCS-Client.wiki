The ActionMenu Class extends BasicGame and consists of a number of clickable buttons that are displayed in the upper right corner of the game board. Each button represents the actions avavable to the player during their turn and includes:
Move, allows the player to move between neighbor cities or fly, by using a city card or travelling to a research station.
Research station, places a research station on the city the player is standing in, provided that the number of research stations already present on the game board is less than 7.
Remove cube, the player can remove 1 cube at a time from a city they stand in. The color that holds the largest amount in that city is prioritized. Otherwise the order o priority goes: blue > yellow >black > red.
Trade, is unavaivable and will spawn a window that akes this known.
Event card, is unavaivable and will spawn a window that akes this known.
Create cure, if a player holds 5 cards of the same color and stands in a city that has a research station, they can develop a cure for the virus of the same color as the spent cards. 

Overall the class thus includes a number of if-statements that checks, what buttons are active and ensures that the players are restricted to 4 actions each turn and that only one action can be performed at a time.

`if (!playerOutTurns) {`
            `if (move.clickWithin(gc)) {`
                `isMoveActive = !isMoveActive;`
                `isResearchSActive = false;`
                `isRemoveCubeActive = false;`
                `isCureActive = false;`
                `isShareActive = false;`
                `isEventCardActive = false;`
                `drawCard.setActive(false);`
            `}`

            `if (researchSt.clickWithin(gc)) {`
                `isResearchSActive = !isResearchSActive;`
                `isMoveActive = false;`
                `isRemoveCubeActive = false;`
                `isCureActive = false;`
                `isShareActive = false;`
                `isEventCardActive = false;`
                `drawCard.setActive(false);`
            `}`

            `if (removeCube.clickWithin(gc)) {`
                `isRemoveCubeActive = !isRemoveCubeActive;`
                `isResearchSActive = false;`
                `isMoveActive = false;`
                `isCureActive = false;`
                `isShareActive = false;`
                `isEventCardActive = false;`
                `drawCard.setActive(false);`
            `}`

            `if (share.clickWithin(gc)) {`
                `isShareActive = !isShareActive;`
                `isMoveActive = false;`
                `isRemoveCubeActive = false;`
                `isResearchSActive = false;`
                `isCureActive = false;`
                `isEventCardActive = false;`
                `drawCard.setActive(false);`
            `}`

            `if (eventCard.clickWithin(gc)) {`
                `isEventCardActive = !isEventCardActive;`
                `isRemoveCubeActive = false;`
                `isMoveActive = false;`
                `isResearchSActive = false;`
                `isCureActive = false;`
                `isShareActive = false;`
                `drawCard.setActive(false);`
            `}`

            `if (cure.clickWithin(gc)) {`
                `isCureActive = !isCureActive;`
                `isMoveActive = false;`
                `isResearchSActive = false;`
                `isRemoveCubeActive = false;`
                `isShareActive = false;`
                `isEventCardActive = false;`
                `drawCard.setActive(false);`
            `}`

        `} else if (playerOutTurns && !endTurn) {`
            `isMoveActive = false;`
            `move.setActive(false);`
            `isResearchSActive = false;`
            `researchSt.setActive(false);`
            `isRemoveCubeActive = false;`
            `removeCube.setActive(false);`
            `isShareActive = false;`
            `share.setActive(false);`
            `isEventCardActive = false;`
            `eventCard.setActive(false);`
            `isCureActive = false;`
            `cure.setActive(false);`
        `} else {`
            `isMoveActive = false;`
            `move.setActive(false);`
            `isResearchSActive = false;`
            `researchSt.setActive(false);`
            `isRemoveCubeActive = false;`
            `removeCube.setActive(false);`
            `isShareActive = false;`
            `share.setActive(false);`
            `isEventCardActive = false;`
            `eventCard.setActive(false);`
            `isCureActive = false;`
            `cure.setActive(false);`
            `drawCard.setActive(false);`
        `} `

Whenever one of the action buttons is clicked, it will change it appearance. The code below is an example of how this is done, in this case it is done for the move action button.

`if (isMoveActive) {`
            `move.setPicIndexNo(23);`
        `} else {`
            `move.setPicIndexNo(6);`
        `}`

After 4 actions, the game moves to the drawcard stage and the player receives 2 cards. If the player's hand now holds more than 7 cards, they enter the discard stage and must discard until they hold 7 cards. The player's does not end before the draw card and discard cards stages have been completed, signified by endTurn turning true.

`if (playerOutTurns && !endTurn) {`
            `drawCard.render(gc, g);`
        `}`

    `}`

    `public void drawCard(GameContainer gc) {`

        `//SEND TIL SERVER`
        `if (draw2Cards < 2) {`
            `if (drawCard.clickWithin(gc) && playerOutTurns && !endTurn) {`
                `System.out.println("CLIENT RULES, SERVER DROOLS!!!");`
                `draw2Cards += 1;`
            `}`
        `} else if (draw2Cards == 2) {`
            `endTurn = true;`
        `}`
    `}`

Latly the class includes getters and setters for its many variables.