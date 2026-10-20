# TsgcDashboardSource_SSE

namespace: esegece.sgcDashboard
assembly: esegece.sgcDashboard.sgcWebSockets
host: none (model, shared by every host)
delphi: TsgcDashboardSource_SSE (unit sgcDashboardWS_Source_SSE)

Add `using esegece.sgcDashboard;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `bool Active { get; set; }` | `bool` |
| `object Card { get; set; }` | `object` |
| `TsgcHTTP1Client Client { get; set; }` | `TsgcHTTP1Client` |
| `TsgcDashboardSourceValueEvent OnValue { get; set; }` | [TsgcDashboardSourceValueEvent](../types/TsgcDashboardSourceValueEvent.md) |
| `TsgcSSEClient SSEClient { get; set; }` | `TsgcSSEClient` |
| `string TitlePath { get; set; }` | `string` |
| `string TrendValuePath { get; set; }` | `string` |
| `string ValueFormat { get; set; }` | `string` |
| `string ValuePath { get; set; }` | `string` |

## Methods

| Method | Returns |
| --- | --- |
| `void Dispose()` | `void` |
| `int ProcessChunk(string aText)` | `int` |
| `bool ProcessEvent(TsgcSSEEvent aEvent)` | `bool` |
| `void ResetStream()` | `void` |

