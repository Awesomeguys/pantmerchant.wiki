Static class for Point Of Sale system.

### Methods

#### `SellItem()`
*Return Type: `int`*  
Sells a single item. Calls [`SellItems(1)`](https://github.com/frostypls/pantmerchant/wiki/_new#sellitemsint-amount).  
Returns the cost of transaction, or `-1` if failed.

#### `SellItems(int amount)`
*Return Type: `int`*  
*Parameters:*
- `int amount` The number of stock items to be sold.

Calculates the cost of the item/s then completes the transaction.  
Returns the cost of transaction, or `-1` if failed.