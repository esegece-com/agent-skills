# TsgcGridFeedSource_WebSocket

namespace: esegece.sgcGrid
assembly: esegece.sgcGrid.sgcWebSockets
host: none (model, shared by every host)
delphi: TsgcGridFeedSource_WebSocket (unit sgcGridWS_Source_WebSocket)

Add `using esegece.sgcGrid;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `bool Active { get; set; }` | `bool` |
| `TsgcWebSocketClient Client { get; set; }` | `TsgcWebSocketClient` |
| `string DeletePath { get; set; }` | `string` |
| `List<string> Fields { get; set; }` | `List<string>` |
| `object Grid { get; set; }` | `object` |
| `TsgcGridData GridData { get; set; }` | [TsgcGridData](../types/TsgcGridData.md) |
| `string KeyPath { get; set; }` | `string` |
| `int MaxRowsPerMessage { get; set; }` | `int` |
| `TsgcGridFeedErrorEvent OnError { get; set; }` | [TsgcGridFeedErrorEvent](../types/TsgcGridFeedErrorEvent.md) |
| `TsgcGridFeedRowEvent OnRow { get; set; }` | [TsgcGridFeedRowEvent](../types/TsgcGridFeedRowEvent.md) |
| `string RowsPath { get; set; }` | `string` |

## Methods

| Method | Returns |
| --- | --- |
| `void Dispose()` | `void` |
| `int ProcessMessage(string aText)` | `int` |
| `TsgcGridData ResolveGridData()` | [TsgcGridData](../types/TsgcGridData.md) |

