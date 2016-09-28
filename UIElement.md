###### Abstract  
Base class for any element of the UI. All buttons in all menus, HUD displays, etc. Anything from a "New Game" button on the main menu to an in-game minimap, to a dropdown context menu should inherit from this class. Can also act as a container for other UI Elements.

### Properties:
#### Name
###### Type: String
Internal name given to the UI element. 

#### Pos
###### Type: Point2D
The position of the UI element. These coordinates are _on screen_. Where the UI element is a part of a UI container, the position is relative to the position of the container, otherwise is relative to the program window.

#### Size
###### Type: Point2D
The width and height of the UI element. Each component of the Point2D refers to the distance of that point from it's corresponding component in the Pos property. A Pos of 10,10 and a Size of 10,20 describes an oblong whose top-left corner is at position 10,10, whose top-right corner is at 20,10, whose bottom-left corner is at 10,30, and whose bottom-right corner is at 20,30.

#### Container
###### Type: UIContainer
The container of the UI element. For when UI elements need to exist within context menus, popup menus, etc.

#### UIElementList
###### Static
###### Type: List<UIElement>
Keeps track of all UI elements which have been created.

#### IClickableList
###### Static
###### Type: List<IClickable>
Keeps track of all the UI elements which implement IClickable.

### Constructors

###### Signature: UIElement (String Name, Point2D Pos, Point2D Size, UIContainer Container)
###### Accepts:
- String Name
- Point2D Pos
- Point2D Size
- UIContainer Container

Sets the Name, Pos, Size and Container properties to the provided values. Registers the UI element to the global list of UIElements and, if the child class implements IClickable, the IClickable list as well.

###### Signature: UIElement (String Name, Point2D Pos, Point2D Size)
###### Accepts:
- String Name
- Point2D Pos
- Point2D Size

Equivalent to calling the initial contstructor with UIContainer.GameWindow as the Container. Also registers the new UI element to the global UI element list. If the child class implements IClickable, registers to the global IClickable list as well.

### Methods
#### Draw
###### Signature: void Draw()
###### This is an Abstract Method
###### Parameters: None
###### Returns: Void
Called by the View class to draw the UI element to the screen.