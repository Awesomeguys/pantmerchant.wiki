Static class that handles the financial system.

### Properties:
**Money**  
*Type: `int`*  
dat cash money.

**Streams**  
*Type: `Dictionary<string, int>`*  
The income and outcome streams in key-value dictionary. The key is the name, and the value is the amount (negative for outcome).

===

### Constructors
Signature: `Finance()`  
Initialises the finance system.

===

### Methods
#### `GetMoney()`
*Return Type: `int`*  
Returns the amount of money in the finance system.

#### `SetMoney(int amount)`
*Return Type: `void`*  
*Parameters:*
- `int amount` The amount of money.

Sets the amount of money in the finance system.

#### `AddMoney(int amount)`
*Return Type: `void`*  
*Parameters:*
- `int amount` The amount of money.

Adds the amount of money into the finance system.

#### `SubtractMoney(int amount)`
*Return Type: `void`*  
*Parameters:*
- `int amount` The amount of money.

Subtracts the amount of money from the finance system.

#### `AddStream(string name, int amount)`
*Return Type: `void`*  
*Parameters:*
- `string name` The key name of the stream.
- `int amount` The value amount of the stream.

Adds a new income/outgoings stream to the finance system.  
Use a positive amount for income, and negative amount for outgoings.

#### `RemoveStream(string name)`
*Return Type: `void`*  
*Parameters:*
- `string name` The key name of the stream.

Removes an income/outgoings stream with the key of `name` from the finance system.

#### `SetStream(string name, int amount)`
*Return Type: `void`*  
*Parameters:*
- `string name` The key name of the stream.
- `int amount` The amount of money.

Sets the value `amount` of an existing stream with key `name`.

#### `GetStreamAmount(string name)`
*Return Type: `int`*  
*Parameters:*
- `string name` The key name of the stream.

Returns the value amount of the stream with key `name`.

#### `GetStreams()`
*Return Type: `Dictionary<string, int>`*  
Returns a copy of the current dictionary of streams.

#### `RemoveAllStreams()`
*Return Type: `void`*  
Removes all streams from the finance system.

#### `GetNetAmount()`
*Return Type: `int`*  
Returns the net amount from all streams.  
Adds up all the amount values of every stream in the dictionary to obtain the net amount.

#### `UpdateMoneyFromNet()`
*Return Type: `void`*  
Adds the current net amount to the money.