## 1, Summary
The `MutableObject` class is an ease-of-use feature that should (more or less) represent a JavaScript object.

## 2, Requirements
* Handling multiple types of elements, that do not have to be defined at design time
* Size/Length should be handled within the class, and should not have to be defined at design time
* Keys should be strings
* It should be JSON stringify-able
* The class should offer an interface with the most common object use-cases: assign, unset, get, has, find, etc

## 3, Interface
### 3.1, create
The class can be instanced via a default constructor.

### 3.2, assign
Sets the value of an item with the given key, if it exists and the `strict` parameter is false.

Otherwise adds a new key:value pair, if the `strict` parameter is false.

If the `strict` parameter is true and the key does not exist, an error will be raised.

### 3.3, unset
Removes a value:key pair from the object, if it exists and the `strict` parameter is false.

If the `strict` parameter is true and the key does not exist, an error will be raised.

### 3.4, get
Returns the value of a given key from the object, if it exists and the `strict` parameter is false.

If the `strict` parameter is true and the key does not exist, an error will be raised.

### 3.5, size
Return the number of key:value pairs in the object.

### 3.6, has
Returns true if the given value or key exists in the object, false otherwise.

### 3.7, keys
Returns a `TStringArray` with the keys of the object.

### 3.8, find
Returns the value of the first value:key pair (in order of adding them) for which the given `TComparatorFunction` returns a truthy value.

Returns nil otherwise, or in case of an empty object.

### 3.9, findKey
Returns the key of the first value:key pair (in order of adding them) for which the given `TComparatorFunction` returns a truthy value.

Returns nil otherwise, or in case of an empty object.

### 3.10, isEmpty
Returns true if the object is empty, false otherwise.

### 3.11, isFrozen
Returns true if the object is frozen, false otherwise.

### 3.12, isPermaFrozen
Returns true if the object is permanently frozen, false otherwise.

### 3.13, difference
TODO

### 3.14, clear
Removes all key:value pairs from the object, if it's not frozen.

### 3.15, freeze
Freezes the object, optionally permanently.

### 3.16, unFreeze
Unfreezes the object, if not permanently frozen.

### 3.17, merge
Adds key:value pairs from given `MutableObject` items, for keys that do not exist on the object.

### 3.18, toJSON
Returns a string with the object converted to a JSON data structure.

Note: If the object handles `TVariant` items that cannot be converted to strings, the function will raise an Exception.

## 4, Example
```
foo := TMutableObject.Create(); // {}
foo.assign('bar', 1); // { 'bar': 1 }
foo.assign('baz', 'a'); // { 'bar': 1, 'baz': 'a' }
foo.assign('baz', 'b'); // { 'bar': 1, 'baz': 'b' }

foo.freeze();
foo.assign('baz', 'c'); // { 'bar': 1, 'baz': 'b' }

bar := TMutableObject.Create(); // {}
bar.assign('xyz', 1); // { 'xyz': 1 }
foo.unfreeze();
foo.merge(bar); // { 'bar': 1, 'baz': 'b', 'xyz': 1 }

// foo.assign('bar', bar); // ERROR: TMutableObject is not TVariant
```