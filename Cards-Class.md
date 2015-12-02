The Cards Class extends BasicGame and thus utilizes the init, update and render functions from Slick2D.

The class is used to create various card objects.

Variables:
    ``private int cardType;``
    ``private int cardIdentifier;``
    ``private Image cardImage;``
    ``private String cityName;``
    ``private int xPos;``
    ``private int yPos;``


`public Cards(String title, int cardType, String cityName, int cardIdentifier) {`
        `super(title);`
        `this.cardType = cardType;`
        `this.cityName = cityName;`
        `this.cardIdentifier = cardIdentifier;`
    `}`

The constructor for Cards consists of a String title, as is standard when using the Slick2D, an int cardType, which is set to represent either blue, yellow, black or red. String cityName is used to identify the city for which each card is relevant. The int cardIdentifier is used to identify whether the card is a city card, an epidemic card or other. Note that epidemic cards are not handled by the client and that only city cards and epidemic cards have been implemented.

The class includes a mouseclick function, that makes the cards in the hand toggle-menu clickable. This is used when discarding excess cards from the player's hand. 

`if (mouseX > xPos && mouseX < xPos + cardImage.getWidth() && mouseY > yPos && mouseY < yPos + cardImage.getHeight() && input.isMousePressed(input.MOUSE_LEFT_BUTTON)) {`
            `System.out.println("YEP");`
            `return true;`
        `} else {`
            `return false;`
        `}`

Lastly the class includes standard getter and setter methods for the variables found in its constructor.


