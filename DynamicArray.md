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
### 3.7, tail
### 3.8, size
### 3.9, isEmpty
### 3.10, isFrozen
### 3.11, size
### 3.12, isEmpty
### 3.13, isFrozen
### 3.15, isPermaFrozen
### 3.16, find
### 3.17, findIndex
### 3.18, difference
### 3.19, clear
### 3.20, map
### 3.21, merge
### 3.22, freeze
### 3.23, unfreeze
### 3.24, toJSON

## 4, Examples