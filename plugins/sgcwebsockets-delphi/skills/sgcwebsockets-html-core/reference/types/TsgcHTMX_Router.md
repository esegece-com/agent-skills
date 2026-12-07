# TsgcHTMX_Router

kind: class
unit: sgcHTMX_Router

## Properties

| Delphi | Type |
| --- | --- |
| `Routes: TsgcHTMX_Routes` | [TsgcHTMX_Routes](./TsgcHTMX_Routes.md) |
| `Version: String (read-only)` | `String` |

## Methods

```pascal
function HandleRequest(const aPath, aMethod, aGuid: string; const aParams: TStringList): string;
function HandleRequest(const aRequest: TsgcHTMXDispatchRequest; const aGuid: string; const aUnfiltered: Boolean): string;
function FindRoute(const aRequest: TsgcHTMXDispatchRequest; const aUnfiltered: Boolean): TsgcHTMX_Route;
function HandleRoute(const aRoute: TsgcHTMX_Route; const aRequest: TsgcHTMXDispatchRequest; const aGuid: string; const aSession: TsgcHTMLSession): string;
function HandleRoute(const aRoute: TsgcHTMX_Route; const aRequest: TsgcHTMXDispatchRequest; const aGuid: string; const aSession: TsgcHTMLSession; const aResponseHeaders: TStrings): string;
```

