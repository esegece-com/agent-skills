# TsgcDiagramStatusBinding

namespace: esegece.sgcDiagram
assembly: esegece.sgcDiagram
host: none (model, shared by every host)
delphi: TsgcDiagramStatusBinding (unit sgcDiagram_Status)

Add `using esegece.sgcDiagram;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Overview

TsgcDiagramStatusBinding (unit sgcDiagram_Status) paints live values over the nodes and connectors of a diagram view: colours, badges, blinking, transparency, hidden items, dashed or animated connectors, the process state of P&ID equipment and the flow of pipes. It never changes the document. The component is part of the Registered edition (SGC_DIAGRAM_ADVANCED). See Live Status for the concepts.

### Rules

| TsgcDiagramStatusRule | Meaning |
| --- | --- |
| Field | The field the rule tests. |
| Operator, Value, Value2 | dsoEqual (default), dsoNotEqual, dsoLess, dsoLessEqual, dsoGreater, dsoGreaterEqual, dsoBetween (Value to Value2), dsoContains, dsoEmpty. |
| Priority | Rules are tried from the highest Priority down, then in collection order. For each effect the first matching rule that sets it wins. |
| Fill, Stroke, StrokeWidth, TextColor | Colours (0 keeps the item colour) and the line width (0 keeps it). Stroke and StrokeWidth apply to connectors too. |
| BadgeText, BadgeColor | A badge drawn on the node. {value}, {field} and {key} in the text are replaced. |
| Blink | The effects alternate with the plain item every 500 ms. |
| Opacity | Percent, 100 (default) unchanged. |
| Hide | Hides the item. |
| Dash, Animate | Connectors: dsdUnchanged (default), dsdSolid, dsdDash, dsdDot or dsdDashDot, and moving dashes. |
| State | Nodes: the process state, dsqUnchanged (default), dsqOff, dsqOn, dsqFault, dsqOpen, dsqClosed or dsqTransit. It sets the state colours, the stencil parts with the condition state=... and, for dsqFault, the fault mark. See Process States and Animated Pipes. |
| Flow | Connectors: the pipe flow, dswUnchanged (default), dswStopped, dswForward or dswReverse. A forward or reverse flow draws dashes that move along the pipe. |

### Threading

Values set from another thread are queued and applied in the main thread, coalesced. In Delphi a console application or a service must call CheckSynchronize. In .NET the values are posted to the SynchronizationContext of the thread that created the binding; without one, call Flush and Tick from the main thread. The view OnChange event fires with dgkStyle when the status repaints an item.

### Example

```csharp
using esegece.sgcDiagram;

public static class StatusBindingSample
{
    // a console program has no SynchronizationContext: it flushes itself
    public static void Render(TsgcDiagramStatusBinding aBinding)
    {
        aBinding.SetValue("pump1", "state", "running");
        aBinding.Flush();
    }
}
```

## Properties

| Property | Type |
| --- | --- |
| `int AccEvents { get; }` | `int` |
| `TsgcDiagramDocument Document { get; }` | [TsgcDiagramDocument](../types/TsgcDiagramDocument.md) |
| `int FlowStep { get; }` | `int` |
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
| `void FlowTick()` | `void` |
| `void Flush()` | `void` |
| `void Refresh()` | `void` |
| `void SetValue(string aKey, string aField, object aValue)` | `void` |
| `void SetValues(string aJSON)` | `void` |
| `bool StatusActive(bool aExport)` | `bool` |
| `bool StatusConnector(TsgcDiagramConnector aConnector, ref TsgcDiagramResolvedStyle aStyle)` | `bool` |
| `TsgcDiagramProcessFlow StatusFlow(TsgcDiagramConnector aConnector, out int aStep, out bool aStatic)` | [TsgcDiagramProcessFlow](../types/TsgcDiagramProcessFlow.md) |
| `bool StatusNode(TsgcDiagramNode aNode, ref TsgcDiagramResolvedStyle aStyle, out bool aHide, out string aBadge, out uint aBadgeColor)` | `bool` |
| `TsgcDiagramProcessState StatusState(TsgcDiagramNode aNode)` | [TsgcDiagramProcessState](../types/TsgcDiagramProcessState.md) |
| `string StatusText(TsgcDiagramItem aItem)` | `string` |
| `void Tick()` | `void` |
| `object ValueOf(string aKey, string aField)` | `object` |

