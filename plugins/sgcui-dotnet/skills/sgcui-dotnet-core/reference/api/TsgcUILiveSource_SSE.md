# TsgcUILiveSource_SSE

namespace: esegece.sgcUICore
assembly: esegece.sgcUICore.sgcWebSockets
host: none (model, shared by every host)
delphi: TsgcUILiveSource_SSE (unit sgcUICoreWS_Live_SSE)

Add `using esegece.sgcUICore;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `bool Active { get; set; }` | `bool` |
| `TsgcUILiveBindings Bindings { get; }` | [TsgcUILiveBindings](../types/TsgcUILiveBindings.md) |
| `TsgcHTTP1Client Client { get; set; }` | `TsgcHTTP1Client` |
| `TsgcUILiveErrorEvent OnError { get; set; }` | [TsgcUILiveErrorEvent](../types/TsgcUILiveErrorEvent.md) |
| `TsgcUILiveMessageEvent OnMessage { get; set; }` | [TsgcUILiveMessageEvent](../types/TsgcUILiveMessageEvent.md) |

## Methods

| Method | Returns |
| --- | --- |
| `void Dispose()` | `void` |
| `int ProcessChunk(string aText)` | `int` |
| `void ResetStream()` | `void` |

