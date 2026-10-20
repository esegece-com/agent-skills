# TsgcGaugeFeedSource_WebSocket

namespace: esegece.sgcGauges
assembly: esegece.sgcGauges.sgcWebSockets
host: none (model, shared by every host)
delphi: TsgcGaugeFeedSource_WebSocket (unit sgcGaugesWS_Source_WebSocket)

Add `using esegece.sgcGauges;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `bool Active { get; set; }` | `bool` |
| `TsgcGaugeFeedBindings Bindings { get; }` | [TsgcGaugeFeedBindings](../types/TsgcGaugeFeedBindings.md) |
| `TsgcWebSocketClient Client { get; set; }` | `TsgcWebSocketClient` |
| `TsgcGaugeFeedErrorEvent OnError { get; set; }` | [TsgcGaugeFeedErrorEvent](../types/TsgcGaugeFeedErrorEvent.md) |
| `TsgcGaugeFeedValueEvent OnValue { get; set; }` | [TsgcGaugeFeedValueEvent](../types/TsgcGaugeFeedValueEvent.md) |

## Methods

| Method | Returns |
| --- | --- |
| `void Dispose()` | `void` |
| `int ProcessMessage(string aText)` | `int` |

