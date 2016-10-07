Static class for Point Of Sale system.

### Methods

#### `SellItem()`
*Return Type: `int`*  
Sells a single item. Calculates the cost of the item then completes the transaction.  
Returns the cost of transaction, or `-1` if failed.

#### `SellItems(int amount)`
*Return Type: `int`*  
*Parameters:*
- `int amount` The number of stock items to be sold.

Sells multiple items. Calculates the cost of the items then completes the transaction.  
Returns the cost of transaction, or `-1` if failed.