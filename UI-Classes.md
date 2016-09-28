## UI Classes
These classes are used to build flexible, dynamic UIs across all domains within the program, including the main menus, in-game menus, and HUD elements.

### UI Element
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
Determines the width and height of the UI element.
