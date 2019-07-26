## Wire-frame
I have made the wire frame for my game which has what it will have on my game and where the objects and where the player is.
It also has where the basic layout of the design is going to be as well
![](file:///C:/Users/amitkumar/Desktop/Capture.PNG)


## Creating objects
After i created a class for my object on my form i added the constructor code so it would place the object on the far right side of the form and get the right image for the object to be. The constructor code also creates the size of the object like 20 by 20       

```
public Planet(int spacing)
        {
            x = 450;
            y = 20;
            width = 20;
            height = 20;
            planetImage = Image.FromFile("planet1.png");
            planetRec = new Rectangle(x, y, width, height);
        }
```