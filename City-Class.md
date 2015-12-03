The purpose of the class is to provide the constructor for initializing city objects, which are displayed on the game board. The City Class provides much of the basis structure for the game play in the sense that most actions the player can take during their turn are closely related to or dependant on a given city object.

Like all the other classes that utilize Slick2D, the City Class extends  BasicGame and thus includes a standard initiate, update and render function.

The constructor for creating a city object is as follows:

`public City(String title, String cityName, int xPos, int yPos, String[] neighborCities, int color) {`
        `super(title);`
        `this.cityName = cityName;`
        `this.xPos = xPos;`
        `this.yPos = yPos;`
        `this.neighborCities = neighborCities;`
        `this.color = color;`
    `}`

The String title is standard for using the Slick2D, String cityName is used as the city's identifier, while int xPos and int yPos are the coordinates of the city. The String[] array neighborCities is used to store the names of all the cities directly connected to the city in question, this information is used to ensure that movement actions are restricted corectly. Lastly the int color represents the color of a givenn city as blue, yellow, black or red.

The Button class is used to make every city a clickable button, enabling the use of the mouseClicked and hoverOver functions fom the button class, when a city is clicked or hovered over respectively.The following if-statements ensure that the city-buttons corelate with the appropriate image files, which are stored in an image array and thus represented here by an int. 

`if (color == 0) {`
            `button = new Button("cityButton", xPos, yPos, 19);`

        `} else if (color == 1) {`

            `button = new Button("cityButton", xPos, yPos, 20);`
        `} else if (color == 2) {`

            `button = new Button("cityButton", xPos, yPos, 21);`
        `} else {`

            `button = new Button("cityButton", xPos, yPos, 22);`
        `}`

The functions for viewing the status toggle menus, managing cubes and movement, as well as placing research stations are all included in the City class.

This if-statement draws an image on the cities that are not electable to move to and issues a warning if more than 3 cubes of the same color are drawn on the same city.


        `button.render(gc, g);`
        `if (cubeBlack == 3 || cubeBlue == 3 || cubeRed == 3 || cubeYellow == 3)`
            `g.drawImage(warning, xPos + 2, yPos - button.getImageWidth() / 2 - warning.getWidth() / 2);`

        `if (moveButtonSelected || removeCubeButtonSelected || placeResearchStationSelected) {`
            `if (!isActive) {`
                `g.drawImage(nonMovableCity, xPos, yPos);`
            `}`
        `}`
    `}`

The following if-statement is used to establish the order in which the cubes should be removed, prioritizing the color that holds the largest amount, as they theoretically pose the bigger threat and thus should be the logical choice. Under circumstances with equal numbers of cubes present it will prioritize: Blue > yellow > black > red. 

`//removeCube(color: string, amount: int)`
    `public void removeCube(List<Player> players, int playerNo) {`

        `if (playerOnLocation(players, playerNo)) {`
            `//IF YELLOW IS GREATEST`
            `if (cubeYellow > cubeBlack && cubeYellow > cubeBlue && cubeYellow > cubeRed) {`
                `cubeYellow -= 1;`
            `}`
            `//IF BLUE IS GREATEST`
            `else if (cubeBlue > cubeBlack && cubeYellow < cubeBlue && cubeBlue > cubeRed) {`
                `cubeBlue -= 1;`
            `}`
            `//IF BLACK IS GREATEST`
            `else if (cubeYellow < cubeBlack && cubeBlack > cubeBlue && cubeBlack > cubeRed) {`
                `cubeBlack -= 1;`
            `}`
            `//IF RED IS GREATEST`
            `else if (cubeRed > cubeBlack && cubeRed > cubeBlue && cubeYellow < cubeRed) {`
                `cubeRed -= 1;`
            `} else {`

                `//ELSE IF ANY CUBE IS ABOVE 0`
                `if (cubeBlue > 0 || cubeBlack > 0 || cubeRed > 0 || cubeYellow > 0) {`
                    `//REMOVE THE CITY COLOR FIRST`
                    `if (color == 0 && cubeBlue > 0) {`
                        `cubeBlue -= 1;`
                    `} else if (color == 1 && cubeYellow > 0) {`
                        `cubeYellow -= 1;`
                    `} else if (color == 2 && cubeBlack > 0) {`
                        `cubeBlack -= 0;`
                    `} else if (color == 3 && cubeRed > 0) {`
                        `cubeRed -= 1;`
                    `} else {`
                        `//OR ELSE JUST REMOVE THEM FROM BLUE TO RED`
                        `if (cubeBlue > 0) {`
                            `cubeBlue -= 1;`
                        `} else if (cubeYellow > 0) {`
                            `cubeYellow -= 1;`
                        `} else if (cubeBlack > 0) {`
                            `cubeBlack -= 1;`
                        `} else if (cubeRed > 0) {`
                            `cubeRed -= 1;`
                        `}`
                    `}`
                `} else {`
                    `System.out.println("DU KAN IKKE FJERNE HVAD DER IKKE ER TOSSE! ");`
                `}`
            `}`
        `} else {`
            `System.out.println("DU ER IKKE ENGANG I DEN BY DIN TOSSE! ");`
        `}`

    `}`

The function for placing research stations checks if the player is present at the appointed city and checks that the amount of research stations on the map does not exceed 7. If these conditions are met, a research station is planted on the city in question.

 `public void placeResearchStation(List<Player> players, int playerno) {`

        `if (playerOnLocation(players, playerno) && !hasResearchSt && noOfResearchStationsLeft > 0) {`
            `hasResearchSt = true;`
        `}`

    `}`

`public void displayResearchCenter(Graphics g) {`
        `if (hasResearchSt) {`
            `g.drawImage(researchStation, xPos + button.getImageWidth() / 2, yPos + button.getImageHeight() / 2);`
        `}`

    `}`

The following if-statement is used to determine what cities the player can move to,by referencing the neighborCities String[], restricting the players movements to cities that are viable only.

`private boolean playerOnLocation(List<Player> players, int playerNo) {`
        `if (cityName.equals(players.get(playerNo).getPlayerPosition().getCityName())) {`
            `return true;`
        `} else {`
            `return false;`
        `}`
    `}`


`public void displayCityOverview(GameContainer gc, Graphics g) {`

is used to display a toggle menu that displays the information: city name, amount of cubes for each color and players present in that city. The amount of cubes are all displayed as follows, color and amount being the only variables. In the example the color is blue and the amount is 0, then 1.

`if (cubeBlue == 0) {`
                `g.setColor(Color.blue);`
                `g.fillRect(firstRowX, firstRowY, cubeSize, cubeSize);`
            `} else if (cubeBlue == 1) {`
                `g.setColor(Color.blue);`
                `g.fillRect(firstRowX, firstRowY, cubeSize, cubeSize);`
                `g.setColor(Color.white);`
                `g.drawString("x 1", firstRowX + stringPosX, firstRowY);`
            `}`

Lastly the City class includes getter and setter methods.



