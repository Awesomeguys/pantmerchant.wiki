## UI Classes
These classes are used to build flexible, dynamic UIs across all domains within the program, including the main menus, in-game menus, and HUD elements.

### UIElement
**This Class is Abstract**

Base class for any element of the UI. All buttons in all menus, HUD displays, etc. Anything from a "New Game" button on the main menu to an in-game minimap, to dropdown context menus inherit from this class. Can also act as a container for other UI Elements.

#### Properties:
##### Name
###### Type: String
Internal name given to the UI element. 

##### Pos
###### Type: Point2D
Determines the on-screen position of the UI element. These coordinates are _on screen_. A value of 0,0 equates to the top-left corner of the window, while a value of 800,600 will equate to the bottom-right corner of an 800x600 window, etc.

##### Size
###### Type: Point2D
Determines the width and height of the UI element. Each component of the Point2D refers to the distance of that point from it's corresponding component in the Pos property. A Pos of 10,10 and a Size of 10,20 describes an oblong whose top-left corner is at position 10,10, whose top-right corner is at 20,10, whose bottom-left corner is at 10,30, and whose bottom-right corner is at 20,30.

#### Constructors
##### Signature: UIElement (String Name, Point2D Pos, Point2D Size)
###### Accepts:
- String Name
- Point2D Pos
- Point2D Size

###### Behaviour:
Sets the Name, Pos and Size fields to the provided values.

#### Methods
##### Signature: void Draw()
###### This is an Abstract Method
###### Parameters: None
###### Returns: Void
Called by the View class to draw the UI element to the screen.

