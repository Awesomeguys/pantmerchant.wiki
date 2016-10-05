Abstract base class to be used by all grid entities.

===

### Properties:
**Position**  
*Type: `Point`*  
The position on the grid.

**Footprint**  
*Type: `List<Point>`*  
A list of grid points relative to the position that the entity will take up.

===

### Constructors
Signature: `BaseEntity(Point Position, List<Point> Footprint)`

**Parameters:**
- `Point Position`
- `List<Point> Footprint`

Sets the Position and Footprint fields to the provided values.
