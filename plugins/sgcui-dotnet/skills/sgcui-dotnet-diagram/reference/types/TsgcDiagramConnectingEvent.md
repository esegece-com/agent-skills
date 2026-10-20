# TsgcDiagramConnectingEvent

namespace: esegece.sgcDiagram
assembly: esegece.sgcDiagram

Delegate. Assign a method with this signature to the matching event.

```csharp
delegate void TsgcDiagramConnectingEvent(object Sender, TsgcDiagramNode aSource, string aSourcePort, TsgcDiagramNode aTarget, string aTargetPort, ref bool aAccept);
```

| Parameter | Type |
| --- | --- |
| `Sender` | `object` |
| `aSource` | [TsgcDiagramNode](TsgcDiagramNode.md) |
| `aSourcePort` | `string` |
| `aTarget` | [TsgcDiagramNode](TsgcDiagramNode.md) |
| `aTargetPort` | `string` |
| `aAccept` | `bool` |

