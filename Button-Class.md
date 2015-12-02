The Button Class extends BasicGame. It is used to create 'clickable' button objects for use in other classes. 

 public Button(String title, int x, int y, int picIndexNo) {

The constructor for a buttonobject includes a String title, which is needed to utilize Slick2D. Int x and int y set the the x-position and the y-position for the button on the game board. Int picIndexNo is a reference number for an image stored in an image array.

@Override
    public void init(GameContainer gameContainer) throws SlickException {
@Override
    public void update(GameContainer gameContainer, int i) throws SlickException {
 @Override
    public void render(GameContainer gc, Graphics g) throws SlickException {

The Slick2D methods used to initialize, update and render.

 public boolean clickWithin(GameContainer gc) {
        org.newdawn.slick.Input input = gc.getInput();
        float mouseX = input.getMouseX();
        float mouseY = input.getMouseY();

        if (mouseX > imgX && mouseX < imgX + images[picIndexNo].getWidth() && mouseY > imgY && mouseY < imgY + images[picIndexNo].getHeight() && input.isMousePressed(input.MOUSE_LEFT_BUTTON)) {
            return true;
        } else {
            return false;
        }

    }

The clickWithin method takes an input from the x-coordinate and the y-coordinate of the mouse and checks whether the mouse is clicked on a button or not.

 
public boolean hoverOver(GameContainer gc) {
        org.newdawn.slick.Input input = gc.getInput();
        float mouseX = input.getMouseX();
        float mouseY = input.getMouseY();

        if (mouseX > imgX && mouseX < imgX + images[picIndexNo].getWidth() && mouseY > imgY && mouseY < imgY + images[picIndexNo].getHeight()) {
            return true;
        } else {
            return false;
        }

    }

The hoverOver method takes an input from the x-coordinate and the y-coordinate of the mouse and checks whether the mouse is hovering above a button or not.
