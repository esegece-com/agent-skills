# TsgcUILiveSource_WebSocket

namespace: esegece.sgcUICore
assembly: esegece.sgcUICore.sgcWebSockets
host: none (model, shared by every host)
delphi: TsgcUILiveSource_WebSocket (unit sgcUICoreWS_Live_WebSocket)

Add `using esegece.sgcUICore;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `bool Active { get; set; }` | `bool` |
| `TsgcUILiveBindings Bindings { get; }` | [TsgcUILiveBindings](../types/TsgcUILiveBindings.md) |
| `TsgcWebSocketClient Client { get; set; }` | `TsgcWebSocketClient` |
| `TsgcUILiveErrorEvent OnError { get; set; }` | [TsgcUILiveErrorEvent](../types/TsgcUILiveErrorEvent.md) |
| `TsgcUILiveMessageEvent OnMessage { get; set; }` | [TsgcUILiveMessageEvent](../types/TsgcUILiveMessageEvent.md) |

## Methods

| Method | Returns |
| --- | --- |
| `void Dispose()` | `void` |
| `int ProcessMessage(string aText)` | `int` |

