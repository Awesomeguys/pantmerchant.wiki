Static class for pants stock management.

### Properties:
**Stock**  
*Type: `int`*  
The amount of stock available.

===

### Constructors
Signature: `Stock()`  
Initialises the stock management system.

===

### Methods

#### `AddStock(int stock)`
*Return Type: `void`*  
*Parameters:*
- `int stock` The number of stock items to be added.

Adds the amount of stock.  

#### `RemoveStock(int stock)`
*Return Type: `void`*  
*Parameters:*
- `int stock` The number of stock items to be removed.

Removes the amount of stock.  

#### `BuyStock(int stock)`
*Return Type: `int`*  
*Parameters:*
- `int stock` The number of stock items to be purchased.

Buys the amount of stock if funds allow.  
Returns the total cost of purchase.

#### `BuyStockByPrice(int price)`
*Return Type: `int`*  
*Parameters:*
- `int price` The max price to purchase stock.

Buys as much stock as possible up to the max `price`, if funds allow.  
Returns the amount of stock purchased.