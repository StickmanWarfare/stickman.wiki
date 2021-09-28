## 1, Summary
A singleton inspired by [Redux Saga](https://redux-saga.js.org/). Aims to resolve asynchronous running of tasks.

## 2, Requirements
* Tasks should be sorted into pre-defined functions with pre-defined keys (sagas)
* Tasks should be callable with ease, with dynamically defined parameters

## 3, Interface
### 3.1, create
The class can be instanced via a default constructor.

### 3.2, addSaga
Adds the given `TSaga` to the state.

### 3.3, call
Runs the saga corresponding to the given key, on a new thread, if it isn't already running.

## 4, Example
```
procedure fastinfo(const args: array of const);
begin
  scriptsHandler.evalScriptLine('fastinfo ' + VariantUtils.VarRecToStr(args[0]));
end;

[...]

threadHandlerModule := TThreadHandler.Create;

fastinfoSaga := TSaga.Create('fastinfo', fastinfo);
threadHandlerModule.addSaga(fastinfoSaga);

[...]

threadHandlerModule.call('fastinfo', ['message']); 
```