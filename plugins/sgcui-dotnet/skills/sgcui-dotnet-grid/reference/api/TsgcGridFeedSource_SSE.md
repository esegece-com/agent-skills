# TsgcGridFeedSource_SSE

namespace: esegece.sgcGrid
assembly: esegece.sgcGrid.sgcWebSockets
host: none (model, shared by every host)
delphi: TsgcGridFeedSource_SSE (unit sgcGridWS_Source_SSE)

Add `using esegece.sgcGrid;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `bool Active { get; set; }` | `bool` |
| `TsgcHTTP1Client Client { get; set; }` | `TsgcHTTP1Client` |
| `string DeletePath { get; set; }` | `string` |
| `List<string> Fields { get; set; }` | `List<string>` |
| `object Grid { get; set; }` | `object` |
| `TsgcGridData GridData { get; set; }` | [TsgcGridData](../types/TsgcGridData.md) |
| `string KeyPath { get; set; }` | `string` |
| `int MaxRowsPerMessage { get; set; }` | `int` |
| `TsgcGridFeedErrorEvent OnError { get; set; }` | [TsgcGridFeedErrorEvent](../types/TsgcGridFeedErrorEvent.md) |
| `TsgcGridFeedRowEvent OnRow { get; set; }` | [TsgcGridFeedRowEvent](../types/TsgcGridFeedRowEvent.md) |
| `string RowsPath { get; set; }` | `string` |
| `TsgcSSEClient SSEClient { get; set; }` | `TsgcSSEClient` |

## Methods

| Method | Returns |
| --- | --- |
| `void Dispose()` | `void` |
| `int ProcessChunk(string aText)` | `int` |
| `int ProcessEvent(TsgcSSEEvent aEvent)` | `int` |
| `void ResetStream()` | `void` |
| `TsgcGridData ResolveGridData()` | [TsgcGridData](../types/TsgcGridData.md) |

