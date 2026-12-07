# TsgcHTMX_Router

unit: sgcHTMX_Router
Edition: All-Access

Add `sgcHTMX_Router` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `Routes: TsgcHTMX_Routes` | [TsgcHTMX_Routes](../types/TsgcHTMX_Routes.md) | `__property TsgcHTMX_Routes * Routes;` |
| `Version: String (read-only)` | `String` | `__property UnicodeString Version /* read-only */;` |

## Methods

Delphi

```pascal
function HandleRequest(const aPath, aMethod, aGuid: string; const aParams: TStringList): string;
function HandleRequest(const aRequest: TsgcHTMXDispatchRequest; const aGuid: string; const aUnfiltered: Boolean): string;
function FindRoute(const aRequest: TsgcHTMXDispatchRequest; const aUnfiltered: Boolean): TsgcHTMX_Route;
function HandleRoute(const aRoute: TsgcHTMX_Route; const aRequest: TsgcHTMXDispatchRequest; const aGuid: string; const aSession: TsgcHTMLSession): string;
function HandleRoute(const aRoute: TsgcHTMX_Route; const aRequest: TsgcHTMXDispatchRequest; const aGuid: string; const aSession: TsgcHTMLSession; const aResponseHeaders: TStrings): string;
```

C++Builder

```cpp
UnicodeString __fastcall HandleRequest(const UnicodeString aPath, const UnicodeString aMethod, const UnicodeString aGuid, TStringList * const aParams);
UnicodeString __fastcall HandleRequest(TsgcHTMXDispatchRequest * const aRequest, const UnicodeString aGuid, const bool aUnfiltered);
TsgcHTMX_Route * __fastcall FindRoute(TsgcHTMXDispatchRequest * const aRequest, const bool aUnfiltered);
UnicodeString __fastcall HandleRoute(TsgcHTMX_Route * const aRoute, TsgcHTMXDispatchRequest * const aRequest, const UnicodeString aGuid, TsgcHTMLSession * const aSession);
UnicodeString __fastcall HandleRoute(TsgcHTMX_Route * const aRoute, TsgcHTMXDispatchRequest * const aRequest, const UnicodeString aGuid, TsgcHTMLSession * const aSession, TStrings * const aResponseHeaders);
```

