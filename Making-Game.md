## Wire-frame
I have made the wire frame for my game which has what it will have on my game and where the objects and where the player is.
It also has where the basic layout of the design is going to be as well
![](C:\Users\amitkumar\Desktop\Capture.PNG)


## Creating objects
After i created a class for my object on my form i added the constructor code so it would place the object on the far right side of the form and get the right image for the object to be. The constructor code also creates the size of the object like 20 by 20 
__       public Planet(int spacing)_
        _{_
            _x = 450;_
            _y = 20;_
            _width = 20;_
            _height = 20;_
            _planetImage = Image.FromFile("planet1.png");_
            _planetRec = new Rectangle(x, y, width, height);_
        _}_