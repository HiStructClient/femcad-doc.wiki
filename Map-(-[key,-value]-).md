Map is intended for fast searching of object using predefined keys.
Example:

`nameKeys = [ "John", "Paul", "George", "Ringo"]`

`ageValues  = [ 12, 22, 32, 42]`

`map1 = Fcs.Types.ObjectMap(nameKeys, ageValues)`

`ageJohn = map1["John"]`

`koko = map1.ContainsKey("John")`

