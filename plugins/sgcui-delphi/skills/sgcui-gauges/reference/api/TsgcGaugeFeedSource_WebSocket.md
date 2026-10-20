# TsgcGaugeFeedSource_WebSocket

unit: sgcGaugesWS_Source_WebSocket

Add `sgcGaugesWS_Source_WebSocket` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `Client: TsgcWebSocketClient` | `TsgcWebSocketClient` | `__property TsgcWebSocketClient * Client;` |
| `Active: Boolean` | `Boolean` | `__property bool Active;` |
| `Bindings: TsgcGaugeFeedBindings` | [TsgcGaugeFeedBindings](../types/TsgcGaugeFeedBindings.md) | `__property TsgcGaugeFeedBindings * Bindings;` |

## Events

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `OnError: TsgcGaugeFeedErrorEvent` | [TsgcGaugeFeedErrorEvent](../types/TsgcGaugeFeedErrorEvent.md) | `__property TsgcGaugeFeedErrorEvent OnError;` |
| `OnValue: TsgcGaugeFeedValueEvent` | [TsgcGaugeFeedValueEvent](../types/TsgcGaugeFeedValueEvent.md) | `__property TsgcGaugeFeedValueEvent OnValue;` |

## Methods

Delphi

```pascal
function ProcessMessage(const aText: string): Integer;
```

C++Builder

```cpp
int __fastcall ProcessMessage(const UnicodeString aText);
```

