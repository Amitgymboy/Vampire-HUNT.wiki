## Pseudo-code
_Display the initial screen._
_Declare the variables to be used._
_Display instructions_
_get a valid player name_
_get a valid number of lives_
_When the user clicks ‘Start’, enable timers to start the game._
_Repeat_
_Move stakes and sword cross the screen._
_Move the player’s character left or right and up or down in response to the arrow keys._
_If a stake and swords reaches the left side of the screen then_
_Place stake and sword at the right side of the screen_
	_Increase score by 1._
	_Display the score._

_If a sword or stake hits the player’s character then_
	_Decrease lives by 1_
	_Display the score._

_Until user clicks the ‘Quit’ button or game is over._


## Wire-frame
I have made the wire frame for my game which has what it will have on my game and where the objects and where the player is.
It also has where the basic layout of the design is going to be as well
![](https://github.com/Amitgymboy/Vampire-HUNT/blob/master/GAme.png)

## Declaring fields
After creating the class for the object i added the code to declare fields that were going to be use in the class in the code
```
       
        // declare fields to use in the class
        public int x, y, width, height;//variables for the rectangle
        public Image stakeImage;//variable for the stake's image
        public Rectangle stakeRec;//variable for a rectangle to place our image in
        public int score;
``` 
## Creating objects
After i created a class for my object on my form i added the constructor code so it would place the object on the far right side of the form and get the right image for the object to be. The constructor code also creates the size of the object like 20 by 20       

```
 public Stake(int spacing)
        {
            x = 700;
            y = spacing;
            width = 44;
            height = 15;
            stakeImage = Image.FromFile("stake.png");
            stakeRec = new Rectangle(x, y, width, height);
        }
```
## Drawing object on form
After this i added to draw up the image of the object onto my form so that it actually shows up
So i added this code in the form code
```
  private void pnlGame_Paint(object sender, PaintEventArgs e)
        {
   	//get the graphics used to paint on the panel control
            g = e.Graphics;
            //call the Planet class's DrawPlanet method to draw the image planet1 
            planet1.drawPlanet(g);
        }
```
And in the object class in put in
```
       // Methods for the Planet class
        public void drawStake(Graphics g)
        {
            stakeRec = new Rectangle(x, y, width, height);
            g.DrawImage(stakeImage, stakeRec);
        }
```
## Making the objects move
To make the objects move and rest at the right side when reaching the right side fully
```
 private void tmrStake_Tick(object sender, EventArgs e)
        {
            for (int i = 0; i < 7; i++)
            {
                planet[i].moveStake();
            }
            panel1.Invalidate();//makes the paint event fire to redraw the panel
        }
```
and this code
```
 public void moveStake()
        {
            x -= 5;

            stakeRec.Location = new Point(x, y);

            if (stakeRec.Location.X < 30)
            {
                x = 550;
                stakeRec.Location = new Point(x, y);
            }

        }
```
To make the objects move at different speeds i needed to add in code to do that and this code here declares
```
 Random xspeed = new Random();
```
and this is the code that picks a random speed that the objects move from 5-15 in panel1 paint code
```
                 // generate a random number from 5 to 15 and put it in rndmspeed
                int rndmspeed = xspeed.Next(5, 20);
                planet[i].x -= rndmspeed;
```
For my sword object i made it move at a faster random speeds so the code was 
```
 // generate a random number from 5 to 20 and put it in rndmspeed
                int rndmspeed = yspeed.Next(15, 30);
                sword[i].x -= rndmspeed;
``` 
## Adding the vampire character
I had to add a new class called Vampire.cs and added this code for the constructor code and to declare some fields
```
 class Vampire
    {
        // declare fields to use in the class

        public int x, y, width, height;//variables for the rectangle
        public Image vampire;//variable for the planet's image

        public Rectangle vampireRec;//variable for a rectangle to place our image in

        //Create a constructor (initialises the values of the fields)
        public Vampire()
        {
            x = 10;
            y = 360;
            width = 50;
            height = 50;
            vampire = Image.FromFile("vampire1.png");
            vampireRec = new Rectangle(x, y, width, height);
        }
```
After this i had to declare the new class as a field in the form so i added this code in the form
```
       Vampire vampire = new Vampire(); 
``` 
and i also had to some code after the constructor code to draw up the vampire
```
 public void drawVampire(Graphics g)
        {

            g.DrawImage(vampire, vampireRec);
        }
```

