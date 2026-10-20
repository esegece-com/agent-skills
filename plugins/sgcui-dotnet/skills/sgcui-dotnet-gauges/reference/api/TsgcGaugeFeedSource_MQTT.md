# TsgcGaugeFeedSource_MQTT

namespace: esegece.sgcGauges
assembly: esegece.sgcGauges.sgcWebSockets
host: none (model, shared by every host)
delphi: TsgcGaugeFeedSource_MQTT (unit sgcGaugesWS_Source_MQTT)

Add `using esegece.sgcGauges;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `bool Active { get; set; }` | `bool` |
| `TsgcGaugeFeedBindings Bindings { get; }` | [TsgcGaugeFeedBindings](../types/TsgcGaugeFeedBindings.md) |
| `TsgcWSProtocol_MQTT_Client Client { get; set; }` | `TsgcWSProtocol_MQTT_Client` |
| `TsgcGaugeFeedErrorEvent OnError { get; set; }` | [TsgcGaugeFeedErrorEvent](../types/TsgcGaugeFeedErrorEvent.md) |
| `TsgcGaugeFeedValueEvent OnValue { get; set; }` | [TsgcGaugeFeedValueEvent](../types/TsgcGaugeFeedValueEvent.md) |

## Methods

| Method | Returns |
| --- | --- |
| `void Dispose()` | `void` |
| `int ProcessPublish(string aTopic, string aText)` | `int` |

