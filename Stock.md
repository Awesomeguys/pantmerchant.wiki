Static class for stock management.

### Properties:
**Amount**  
*Type: `int`*  
The amount of stock available. Read-only.

**AmountPerDay**  
*Type: `int`*  
*Accessors:*
- `get` Returns AmountPerDay.
- `set` Sets AmountPerDay to value. Updates the stock finance stream.

The amount of stock to automatically purchase each day.

===

### Constructors
Signature: `Stock()`  
Initialises the stock management system.  
Adds stock finance stream.

===

### Methods

#### `Add(int amount)`
*Return Type: `bool`*  
*Parameters:*
- `int amount` The number of stock items to be added.

Adds the amount of stock.  
Returns true if successful.

#### `Reduce(int amount)`
*Return Type: `bool`*  
*Parameters:*
- `int amount` The number of stock items to be reduced.

Reduces the amount of stock.  
Returns true if successful.

#### `Set(int amount)`
*Return Type: `bool`*  
*Parameters:*
- `int amount` The number of stock items to set.

Sets the amount of stock.  
Returns true if successful.

#### `Clear()`
*Return Type: `void`*  

Removes all stock.

#### `Update()`
*Return Type: `void`*  

Adds the amount per day to the stockpile.