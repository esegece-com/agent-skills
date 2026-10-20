# TsgcDashboardSource_WebSocket

namespace: esegece.sgcDashboard
assembly: esegece.sgcDashboard.sgcWebSockets
host: none (model, shared by every host)
delphi: TsgcDashboardSource_WebSocket (unit sgcDashboardWS_Source_WebSocket)

Add `using esegece.sgcDashboard;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `bool Active { get; set; }` | `bool` |
| `object Card { get; set; }` | `object` |
| `TsgcWebSocketClient Client { get; set; }` | `TsgcWebSocketClient` |
| `TsgcDashboardSourceValueEvent OnValue { get; set; }` | [TsgcDashboardSourceValueEvent](../types/TsgcDashboardSourceValueEvent.md) |
| `string TitlePath { get; set; }` | `string` |
| `string TrendValuePath { get; set; }` | `string` |
| `string ValueFormat { get; set; }` | `string` |
| `string ValuePath { get; set; }` | `string` |

## Methods

| Method | Returns |
| --- | --- |
| `void Dispose()` | `void` |
| `bool ProcessMessage(string aText)` | `bool` |

