## 1, Summary
A singleton inspired by [Sentry IO](https://sentry.io/). An automated diagnostic/issue report tool.

Dependency: [MutableObject](https://github.com/StickmanWarfare/stickman/wiki/MutableObject)

## 2, Requirements
* Should be able to report JSON data to local files and to the database
* Reports should contain information about the current exception, application context, and breadcrumbs
* Breadcrumbs should be addable easily

## 3, Interface
### 3.1, create
The class can be instanced via a default constructor. It will set the application context.

### 3.2, addBreadcrumb
Adds a breadcrumb to the current state. Will remove the earliest breadcrumb when over `MAX_BREADCRUMBS`.

### 3.3, reportError
Writes the current state to JSON, and dumps it to a local timestamped file. Will clear all breadcrumbs.

### 3.4, makeBreadcrumb (global)
Creates a `TBreadcrumb` from a given message, or message and `TMutableObject`.

## 4, Example
```
sentryModule.addBreadcrumb(makeBreadcrumb('called initializeAll'));

[...]
on E:Exception do
  begin
    sentryModule.reportError(E, 'Fatal Error');
[...]
```