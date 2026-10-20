# TsgcPlannerDrawItemEvent

namespace: esegece.sgcPlanner
assembly: esegece.sgcPlanner

Delegate. Assign a method with this signature to the matching event.

```csharp
delegate void TsgcPlannerDrawItemEvent(object Sender, TsgcUICanvas aCanvas, TsgcPlannerItem aItem, int aLeft, int aTop, int aRight, int aBottom, ref bool aDefaultDraw);
```

| Parameter | Type |
| --- | --- |
| `Sender` | `object` |
| `aCanvas` | [TsgcUICanvas](TsgcUICanvas.md) |
| `aItem` | [TsgcPlannerItem](TsgcPlannerItem.md) |
| `aLeft` | `int` |
| `aTop` | `int` |
| `aRight` | `int` |
| `aBottom` | `int` |
| `aDefaultDraw` | `bool` |

