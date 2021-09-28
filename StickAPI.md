/!\ HEAVILY WIP /!\

## 1, Summary
A simple client-side API over communication to the server-side REST API.

Intended to be used together with [ThreadHandler](https://github.com/StickmanWarfare/stickman/wiki/ThreadHandler).

Dependency: [Indy](https://www.indyproject.org/)

## 2, Requirements
* All request types should be usable as static class functions
* Handling both HTTP and HTTPS requests
* Handling JSON responses
* Handling encoding

## 3, Interface
## 3.1, GET
A simple GET request to the given route. Returns the response as a `QJSON` object.

## 4, Example
```
procedure printServertime(const args: array of const);
var
  response: TApiResponse;
begin
  response := TApi.GET('servertime');
  scriptsHandler.evalscriptline('display ' + response.data.getString(['data', 'nev']));
end;
```