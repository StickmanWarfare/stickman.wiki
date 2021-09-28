## 1, Summary
The `DynamicArray` class is an ease-of-use feature that should (more or less) represent a JavaScript array.

## 2, Requirements
* Handling multiple types of elements, that do not have to be defined at design time
* Size/Length should be handled within the class, and should not have to be defined at design time
* Indexes should be expected as non-negative integers from zero up, however it should handle all ordinal types and enums
* It should be JSON stringify-able
* The class should offer an interface with the most common array use-cases: push, pop, at, map, filter, find, size, etc

## 3, Interface
### 3.1, create
The class can be instanced via a default constructor, or by passing a `TVariantArray` of elements.

### 3.2, push
Appends an element to the end of the array, returns the index at which it was inserted.

Returns -1 if the array is frozen.

### 3.3, pop
Removes an element from the end of the array, returns the given element.

Returns nil if the array is empty or frozen.

### 3.4, items
Returns a `TVariantArray` of elements in the array.

### 3.5, at
Returns an element at the specified index.

Returns nil if the array is empty or in case of an invalid index.

### 3.6, head
Returns the first element of the array.

Returns nil if the array is empty.

### 3.7, tail
Returns a `TVariantArray` of all items in the array except the head.

Returns nil if the array is empty.

### 3.8, size
Returns the length of the array.

### 3.9, isEmpty
Returns true if the array is empty, false otherwise.

### 3.10, isFrozen
Returns true if the array is frozen, false otherwise.

### 3.11, isPermaFrozen
Returns true if the array is permanently frozen, false otherwise.

### 3.12, find
Returns the first element for which the given `TComparatorFunction` returns a truthy value.

Returns nil otherwise, or in case of an empty array.

### 3.13, findIndex
Returns the index of the first element for which the given `TComparatorFunction` returns a truthy value.

Returns -1 otherwise, or in case of an empty array.

### 3.14, difference
TODO

### 3.15, clear
Removes all elements from the array, if it's not frozen.

### 3.16, map
Applies the given `TMutatorFunction` to each element of the array, if it's not frozen.

### 3.17, merge
TODO

### 3.18, freeze
Freezes the array, optionally permanently.

### 3.19, unfreeze
Unfreezes the array, if it's not permanently frozen.

### 3.20, toJSON
Returns a string with the array converted to a JSON data structure.

Note: If the array handles `TVariant` items that cannot be converted to strings, the function will raise an Exception.

## 4, Example
```
foo := TDynamicArray.Create();  // []
foo.push(1); // [1]
foo.push(2); // [1, 2]
foo.pop(); // [1]
foo.push(foo.head()); // [1, 1]
foo.push('a'); // [1, 1, 'a']

foo.freeze();
foo.push(2); // [1, 1, 'a']

bar := TDynamicArray.Create();  // []
// foo.push(bar); // ERROR: TDynamicArray is not TVariant
```