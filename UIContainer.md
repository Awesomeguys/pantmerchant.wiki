###### Inherits: UIElement
This class is used to provide containers for other UI elements, for use in menus, or the HUD, etc.

### Properties:
#### ChildElements
###### Type: List<UIElement>
List containing the UI elements which are contained by this UI container.

#### GameWindow
###### Static
###### Type: UIContainer
Static UI container used for placing UI elements within the "root" container, the game window.

### Constructors
#### Signature: UIContainer (List<UIElement> ChildElements, String Name, Point2D Pos, Point2D Size)
###### Parameters:
- List<UIElement>: ChildElements
- String Name
- Point2D Pos
- Point2D Size

Sets the ChildElements, Name, Pos and Size fields to the provided values.
