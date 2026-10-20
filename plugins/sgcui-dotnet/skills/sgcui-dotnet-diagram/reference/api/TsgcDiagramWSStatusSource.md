# TsgcDiagramWSStatusSource

namespace: esegece.sgcDiagram
assembly: esegece.sgcDiagram.sgcWebSockets
host: none (model, shared by every host)
delphi: TsgcDiagramWSStatusSource (unit sgcDiagramWS_Status)

Add `using esegece.sgcDiagram;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `bool Active { get; set; }` | `bool` |
| `TsgcDiagramStatusBinding Binding { get; set; }` | `TsgcDiagramStatusBinding` |
| `object Client { get; set; }` | `object` |
| `string FieldPath { get; set; }` | `string` |
| `string KeyPath { get; set; }` | `string` |
| `TsgcDiagramWSStatusMode Mode { get; set; }` | [TsgcDiagramWSStatusMode](../types/TsgcDiagramWSStatusMode.md) |
| `string Topic { get; set; }` | `string` |
| `string ValuePath { get; set; }` | `string` |

## Events

| Event | Handler |
| --- | --- |
| `OnMessage` | [TsgcDiagramWSStatusMessageEvent](../types/TsgcDiagramWSStatusMessageEvent.md) |

## Methods

| Method | Returns |
| --- | --- |
| `void Dispose()` | `void` |
| `int ProcessChunk(string aText)` | `int` |
| `bool ProcessMessage(string aText)` | `bool` |
| `bool ProcessPublish(string aTopic, string aText)` | `bool` |
| `void ResetStream()` | `void` |

