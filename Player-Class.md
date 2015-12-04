The Player Class extends BasicGame and thus includes the init, update and render functions of Slick2D. The player class is used to check and draw the location of the 4 players, setting the conditions for their movement, assigning them roles and displaying a visual representation of their unused turns. 

`for (int i = 0; i < playerImage.length; i++) {`
            `playerImage[i] = new Image("assets/guielements/players/" + i + ".png");`
        `}`

        `role = new Roles("Role", 0);`
        `role.init(gc);`
    `}`

The above for loop ensures that each of the four players are assigned a playerImage and a role in the init. In the update function, the playerCards array is updated along with the player's position, which is set to be equal to its current location and checks if a player has any turns left.

`role.update(gc, i);`

        `for (int j = 0; j < playerCards.length; j++ ) {`
            `playerCards[j].update(gc, i);`
        `}`


        `if (turnsLeft == 0) {`
            `outOfTurns = true;`
        `}`

        `xPos = currentLocation.getxPos();`
        `yPos = currentLocation.getyPos();`
    `}`

In the render function, this if-statement draws the 4 players on the cities' hoverOver menu. The image assigned each player depends on their given role.

`if (playerID == 0)`
            `g.drawImage(playerImage[roleP1], xPos - 10, yPos + 135);`
        `else if (playerID == 1)`
            `g.drawImage(playerImage[roleP2], xPos + 35, yPos + 135);`
        `else if (playerID == 2)`
            `g.drawImage(playerImage[roleP3], xPos - 10, yPos + 180);`
        `else`
            `g.drawImage(playerImage[roleP4], xPos + 35, yPos + 180);`
    `}`


The if-statement below sets the conditions for isMovableTo, ensuring that players can only move to neighbor cities or cities that hold a research station.

`public boolean checkMovability(City city) {`
        `if ((getNeighborCityAsList().contains(city.getCityName())) || (currentLocation.isHasResearchSt() && city.isHasResearchSt())) {`
            `return true;`
        `} else`
            `return false;`
    `}`


Lastly, the class includes getters and setters, one of which is used to set the conditions for using a city card as a means of travel. 

` public void setPlayerPosition(City city) {`

        `//IF YOU ARE NEXT TO A CITY OR ON A CITY WITH A RESEARCH STATION`
        `if (checkMovability(city)) {`
            `this.currentLocation = city;`
        `}`
        `//ONLY IN THE INSTANCE WHERE YOU USE A CARD FOR TRAVEL!`
        `else if (convertHandToStringList().contains(city.getCityName()) && !checkMovability(city)) {`
            `this.currentLocation = city;`
            `hand.remove(city.getPlayerCards());`

        `}`
    `}`

  