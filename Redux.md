## 1, Summary
A singleton inspired by [ReduxJS](https://redux.js.org/). A global application state handler that can only be accessed by pre-defined actions, mutators, and selectors. Aims to solve the problems of dependency hell and shared memory usage.

Dependency: [MutableObject](https://github.com/StickmanWarfare/stickman/wiki/MutableObject)

## 2, Requirements
* State for a given concern is handled by a `TStore`
* Any number of stores can exist within the application
* The state of a store is handled internally
* The state of a store can only be altered by pre-defined functions (reducers)
* The parameters (state and action) of a reducer are immutable
* The reducers can only be run by dispatching their respective actions
* Actions have to be pre-defined and immutable
* The store state can only be queried by pre-defined functions (selectors)
* Reducers and selectors must be pure and have no side-effects

## 3, TStore Interface
### 3.1, create
A `TStore` can be instanced by supplying a `TState` and a `TReducer`.

### 3.2, getState
Returns the state of the store.

### 3.3, dispatch
Dispatches a `TAction` over the store reducer. Afterward all listeners are ran, in order of adding them.

### 3.4, subscribe
Adds a `TCallback` to the store, which will be run on each dispatched action.

## 4, Example
```
function makeExampleStoreState: TState;
begin
  result := TMutableObject.Create();
  result.assign('foo', 5);
  result.assign('bar', 'asd');
end; 

function setBarReducer(state: TState; action: TAction): TState;
begin
  result := state;
  result.assign('bar', action.payload.get('bar'));
end;

function setFooPlusFiveReducer(state: TState; action: TAction): TState;
begin
  result := state;
  result.assign('foo', action.payload.get('foo') + 5);
end;

function exampleStoreReducer(state: TState; action: TAction): TState;
begin
  result := state;
  if action.key = 'setFooPlusFive' then
    result := setFooPlusFiveReducer(state, action)
  else if action.key = 'setBar' then
    result := setBarReducer(state, action);
end;

function makeExampleStore: TStore;
begin
  result := TStore.Create(makeExampleStoreState(), exampleStoreReducer);
end;
```