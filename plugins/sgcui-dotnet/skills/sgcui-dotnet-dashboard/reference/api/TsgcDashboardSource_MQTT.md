# TsgcDashboardSource_MQTT

namespace: esegece.sgcDashboard
assembly: esegece.sgcDashboard.sgcWebSockets
host: none (model, shared by every host)
delphi: TsgcDashboardSource_MQTT (unit sgcDashboardWS_Source_MQTT)

Add `using esegece.sgcDashboard;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `bool Active { get; set; }` | `bool` |
| `object Card { get; set; }` | `object` |
| `TsgcWSProtocol_MQTT_Client Client { get; set; }` | `TsgcWSProtocol_MQTT_Client` |
| `TsgcDashboardSourceValueEvent OnValue { get; set; }` | [TsgcDashboardSourceValueEvent](../types/TsgcDashboardSourceValueEvent.md) |
| `string TitlePath { get; set; }` | `string` |
| `string Topic { get; set; }` | `string` |
| `string TrendValuePath { get; set; }` | `string` |
| `string ValueFormat { get; set; }` | `string` |
| `string ValuePath { get; set; }` | `string` |

## Methods

| Method | Returns |
| --- | --- |
| `void Dispose()` | `void` |
| `bool ProcessPublish(string aTopic, string aText)` | `bool` |

