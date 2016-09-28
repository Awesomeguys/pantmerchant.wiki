### IClickable
###### Interface
This interface is used to implement click actions.

#### Properties
##### ClickAction
###### Type: Delegate
Action performed when the implementing object has been "clicked" on.

#### Methods
##### Signature: bool IsClicked()
###### Parameters: None
###### Returns: Boolean
###### From: IClickable
Called by the controller to determine if the element has been clicked.

##### Signature: void DoClickAction()
###### Parameters: None
###### Returns: Void
Calls the method pointed to by the ClickAction delegate.