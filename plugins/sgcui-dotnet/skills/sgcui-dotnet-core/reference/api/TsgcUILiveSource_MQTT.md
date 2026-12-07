# TsgcUILiveSource_MQTT

namespace: esegece.sgcUICore
assembly: esegece.sgcUICore.sgcWebSockets
host: none (model, shared by every host)
delphi: TsgcUILiveSource_MQTT (unit sgcUICoreWS_Live_MQTT)

Add `using esegece.sgcUICore;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `bool Active { get; set; }` | `bool` |
| `TsgcUILiveBindings Bindings { get; }` | [TsgcUILiveBindings](../types/TsgcUILiveBindings.md) |
| `TsgcWSProtocol_MQTT_Client Client { get; set; }` | `TsgcWSProtocol_MQTT_Client` |
| `TsgcUILiveErrorEvent OnError { get; set; }` | [TsgcUILiveErrorEvent](../types/TsgcUILiveErrorEvent.md) |
| `TsgcUILiveMessageEvent OnMessage { get; set; }` | [TsgcUILiveMessageEvent](../types/TsgcUILiveMessageEvent.md) |

## Methods

| Method | Returns |
| --- | --- |
| `void Dispose()` | `void` |
| `int ProcessPublish(string aTopic, string aText)` | `int` |

