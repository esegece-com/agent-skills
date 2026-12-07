# TsgcUILiveSource_WebSocket

unit: sgcUICoreWS_Live_WebSocket

Add `sgcUICoreWS_Live_WebSocket` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `Client: TsgcWebSocketClient` | `TsgcWebSocketClient` | `__property TsgcWebSocketClient * Client;` |
| `Active: Boolean` | `Boolean` | `__property bool Active;` |
| `Bindings: TsgcUILiveBindings` | [TsgcUILiveBindings](../types/TsgcUILiveBindings.md) | `__property TsgcUILiveBindings * Bindings;` |

## Events

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `OnError: TsgcUILiveErrorEvent` | [TsgcUILiveErrorEvent](../types/TsgcUILiveErrorEvent.md) | `__property TsgcUILiveErrorEvent OnError;` |
| `OnMessage: TsgcUILiveMessageEvent` | [TsgcUILiveMessageEvent](../types/TsgcUILiveMessageEvent.md) | `__property TsgcUILiveMessageEvent OnMessage;` |

## Methods

Delphi

```pascal
function ProcessMessage(const aText: string): Integer;
```

C++Builder

```cpp
int __fastcall ProcessMessage(const UnicodeString aText);
```

