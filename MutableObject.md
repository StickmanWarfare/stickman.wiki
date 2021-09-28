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
### 3.3, unset
### 3.4, get
### 3.5, size
### 3.6, has
### 3.7, keys
### 3.8, find
### 3.9, findKey
### 3.10, isEmpty
### 3.11, isFrozen
### 3.12, isPermafrozen
### 3.13, difference
### 3.14, clear
### 3.15, freeze
### 3.16, unFreeze
### 3.17, merge
### 3.18, toJSON

## 4, Example