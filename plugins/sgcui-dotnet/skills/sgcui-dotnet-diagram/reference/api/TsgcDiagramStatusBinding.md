# TsgcDiagramStatusBinding

namespace: esegece.sgcDiagram
assembly: esegece.sgcDiagram
host: none (model, shared by every host)
delphi: TsgcDiagramStatusBinding (unit sgcDiagram_Status)

Add `using esegece.sgcDiagram;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `int AccEvents { get; }` | `int` |
| `TsgcDiagramDocument Document { get; }` | [TsgcDiagramDocument](../types/TsgcDiagramDocument.md) |
| `int FlushCount { get; }` | `int` |
| `bool IncludeStatus { get; set; }` | `bool` |
| `string KeyColumn { get; set; }` | `string` |
| `string KeyProp { get; set; }` | `string` |
| `TsgcDiagramStatusKeySource KeySource { get; set; }` | [TsgcDiagramStatusKeySource](../types/TsgcDiagramStatusKeySource.md) |
| `bool Phase { get; }` | `bool` |
| `bool ReduceMotion { get; set; }` | `bool` |
| `TsgcDiagramStatusRules Rules { get; set; }` | [TsgcDiagramStatusRules](../types/TsgcDiagramStatusRules.md) |
| `bool ShowValueText { get; set; }` | `bool` |
| `SynchronizationContext SynchronizationContext { get; set; }` | `SynchronizationContext` |
| `IsgcUITable Table { get; set; }` | [IsgcUITable](../types/IsgcUITable.md) |
| `object View { get; set; }` | `object` |

## Events

| Event | Handler |
| --- | --- |
| `OnEvaluate` | [TsgcDiagramStatusEvaluateEvent](../types/TsgcDiagramStatusEvaluateEvent.md) |
| `OnStatusChanged` | [TsgcDiagramStatusChangedEvent](../types/TsgcDiagramStatusChangedEvent.md) |

## Methods

| Method | Returns |
| --- | --- |
| `void Clear()` | `void` |
| `void Dispose()` | `void` |
| `bool EffectsOf(TsgcDiagramItem aItem, out TsgcDiagramStatusEffects aEffects)` | `bool` |
| `void Flush()` | `void` |
| `void Refresh()` | `void` |
| `void SetValue(string aKey, string aField, object aValue)` | `void` |
| `void SetValues(string aJSON)` | `void` |
| `bool StatusActive(bool aExport)` | `bool` |
| `bool StatusConnector(TsgcDiagramConnector aConnector, ref TsgcDiagramResolvedStyle aStyle)` | `bool` |
| `bool StatusNode(TsgcDiagramNode aNode, ref TsgcDiagramResolvedStyle aStyle, out bool aHide, out string aBadge, out uint aBadgeColor)` | `bool` |
| `string StatusText(TsgcDiagramItem aItem)` | `string` |
| `void Tick()` | `void` |
| `object ValueOf(string aKey, string aField)` | `object` |

