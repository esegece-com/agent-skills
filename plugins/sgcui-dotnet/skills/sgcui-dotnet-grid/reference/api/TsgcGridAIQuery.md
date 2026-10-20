# TsgcGridAIQuery

namespace: esegece.sgcGrid
assembly: esegece.sgcGrid.sgcHTML
host: none (model, shared by every host)
delphi: TsgcGridAIQuery (unit sgcGridWS_AI)

Add `using esegece.sgcGrid;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `bool Active { get; set; }` | `bool` |
| `TsgcHTMLAIAssistant Assistant { get; set; }` | `TsgcHTMLAIAssistant` |
| `object Grid { get; set; }` | `object` |
| `TsgcGridData GridData { get; set; }` | [TsgcGridData](../types/TsgcGridData.md) |
| `TsgcUINotifyEvent OnApplied { get; set; }` | [TsgcUINotifyEvent](../types/TsgcUINotifyEvent.md) |
| `TsgcGridAIErrorEvent OnError { get; set; }` | [TsgcGridAIErrorEvent](../types/TsgcGridAIErrorEvent.md) |

## Methods

| Method | Returns |
| --- | --- |
| `bool Ask(string aQuestion)` | `bool` |
| `void Dispose()` | `void` |
| `string LastExplanation()` | `string` |
| `void Reset()` | `void` |
| `TsgcGridData ResolveGridData()` | [TsgcGridData](../types/TsgcGridData.md) |

