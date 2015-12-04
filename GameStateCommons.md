 A class that holds commons throughout the different gamestates (ie. inputscreen, lobby, gameboard). The server assigns the player ID and in essense the players no and role at the very get go when the client is accepted but there is no reason to call the server and ask for this information more than once, so we store it in a common library that is parsed through every state when being initiliazed. The entire class is just getters and setters




   ` public int getPlayerNo() {`
        `return playerNo;`
    `}`

    `public void setPlayerNo(int player) {`
        `this.playerNo = player;`
    `}`

    `public List<Player> getPlayers() {`
        `return players;`
    `}`

    `public boolean isAnimationStatus() {`
        `return animationStatus;`
    `}`

    `public void setAnimationStatus(boolean animationStatus) {`
        `this.animationStatus = animationStatus;`
    `}`
