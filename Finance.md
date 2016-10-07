Static class that handles the financial system.

### Properties:
**Money**  
*Type: `int`*  
dat cash money.

**Streams**  
*Type: `List<FinanceStream>`*  
A list of income/outgoing streams.

===

### Constructors
Signature: `Finance()`  
Initialises the finance system.

===

### Methods

#### `CalculateNetAmount()`
*Return Type: `int`*  
Returns the net amount from all streams.  
Adds up all the amount values of each stream in the list to obtain the net amount.

#### `UpdateMoneyFromNet()`
*Return Type: `void`*  
Adds the current net amount to the money.