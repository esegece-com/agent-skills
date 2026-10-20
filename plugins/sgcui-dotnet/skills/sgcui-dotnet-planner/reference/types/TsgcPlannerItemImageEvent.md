# TsgcPlannerItemImageEvent

namespace: esegece.sgcPlanner
assembly: esegece.sgcPlanner

Delegate. Assign a method with this signature to the matching event.

```csharp
delegate bool TsgcPlannerItemImageEvent(object Sender, TsgcPlannerItem aItem, int aImageIndex, int aWidth, int aHeight, out TsgcUIARGBBuffer aImage);
```

| Parameter | Type |
| --- | --- |
| `Sender` | `object` |
| `aItem` | [TsgcPlannerItem](TsgcPlannerItem.md) |
| `aImageIndex` | `int` |
| `aWidth` | `int` |
| `aHeight` | `int` |
| `aImage` | [TsgcUIARGBBuffer](TsgcUIARGBBuffer.md) |

