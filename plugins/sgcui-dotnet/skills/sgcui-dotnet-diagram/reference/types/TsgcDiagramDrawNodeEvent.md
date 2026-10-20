# TsgcDiagramDrawNodeEvent

namespace: esegece.sgcDiagram
assembly: esegece.sgcDiagram

Delegate. Assign a method with this signature to the matching event.

```csharp
delegate void TsgcDiagramDrawNodeEvent(object Sender, TsgcUICanvas aCanvas, TsgcDiagramNode aNode, TsgcDiagramRect aRect, double aZoom, double aScale, ref bool aDefault);
```

| Parameter | Type |
| --- | --- |
| `Sender` | `object` |
| `aCanvas` | [TsgcUICanvas](TsgcUICanvas.md) |
| `aNode` | [TsgcDiagramNode](TsgcDiagramNode.md) |
| `aRect` | [TsgcDiagramRect](TsgcDiagramRect.md) |
| `aZoom` | `double` |
| `aScale` | `double` |
| `aDefault` | `bool` |

