# TsgcGridFeedSource_MQTT

namespace: esegece.sgcGrid
assembly: esegece.sgcGrid.sgcWebSockets
host: none (model, shared by every host)
delphi: TsgcGridFeedSource_MQTT (unit sgcGridWS_Source_MQTT)

Add `using esegece.sgcGrid;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `bool Active { get; set; }` | `bool` |
| `TsgcWSProtocol_MQTT_Client Client { get; set; }` | `TsgcWSProtocol_MQTT_Client` |
| `string DeletePath { get; set; }` | `string` |
| `List<string> Fields { get; set; }` | `List<string>` |
| `object Grid { get; set; }` | `object` |
| `TsgcGridData GridData { get; set; }` | [TsgcGridData](../types/TsgcGridData.md) |
| `string KeyPath { get; set; }` | `string` |
| `int MaxRowsPerMessage { get; set; }` | `int` |
| `TsgcGridFeedErrorEvent OnError { get; set; }` | [TsgcGridFeedErrorEvent](../types/TsgcGridFeedErrorEvent.md) |
| `TsgcGridFeedRowEvent OnRow { get; set; }` | [TsgcGridFeedRowEvent](../types/TsgcGridFeedRowEvent.md) |
| `string RowsPath { get; set; }` | `string` |
| `string Topic { get; set; }` | `string` |

## Methods

| Method | Returns |
| --- | --- |
| `void Dispose()` | `void` |
| `int ProcessPublish(string aTopic, string aText)` | `int` |
| `TsgcGridData ResolveGridData()` | [TsgcGridData](../types/TsgcGridData.md) |

