# TsgcDashboardSource_WebSocket

unit: sgcDashboardWS_Source_WebSocket

Add `sgcDashboardWS_Source_WebSocket` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `Client: TsgcWebSocketClient` | `TsgcWebSocketClient` | `__property TsgcWebSocketClient * Client;` |
| `Active: Boolean` | `Boolean` | `__property bool Active;` |
| `Card: TComponent` | `TComponent` | `__property TComponent * Card;` |
| `TitlePath: string` | `string` | `__property UnicodeString TitlePath;` |
| `TrendValuePath: string` | `string` | `__property UnicodeString TrendValuePath;` |
| `ValueFormat: string` | `string` | `__property UnicodeString ValueFormat;` |
| `ValuePath: string` | `string` | `__property UnicodeString ValuePath;` |

## Events

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `OnValue: TsgcDashboardSourceValueEvent` | [TsgcDashboardSourceValueEvent](../types/TsgcDashboardSourceValueEvent.md) | `__property TsgcDashboardSourceValueEvent OnValue;` |

## Methods

Delphi

```pascal
function ProcessMessage(const aText: string): Boolean;
```

C++Builder

```cpp
bool __fastcall ProcessMessage(const UnicodeString aText);
```

