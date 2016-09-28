###### Inherits: UIElement
###### Implements: IClickable
This class is used to create dynamic menus, from the main menu, to in-game context menus.

### Properties:
#### Title
###### Type: String
Text displayed on the menu button

### Constructors
#### Signature: MenuElement (String Title, Delegate ClickAction, String Name, Point2D Pos, Point2D Size, UIContainer Container)
###### Parameters:
- String Title
- Delegate ClickAction
- String Name
- Point2D Pos
- Point2D Size
- UIContainer: Container

Sets the Title, ClickAction, Name, Pos, Size, and Container fields to the provided values.

#### Signature: MenuElement (String Title, Delegate ClickAction, String Name, Point2D Pos, Point2D Size, UIContainer Container)
###### Parameters:
- String Title
- Delegate ClickAction
- String Name
- Point2D Pos
- Point2D Size

Equivalent to calling the initial constructor with Container set to UIContainer.GameWindow.
