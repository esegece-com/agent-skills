# TsgcPivotCustomAggregateEvent

namespace: esegece.sgcPivotGrid
assembly: esegece.sgcPivotGrid

Delegate. Assign a method with this signature to the matching event.

```csharp
delegate void TsgcPivotCustomAggregateEvent(object Sender, TsgcPivotField aField, string[] aRowMembers, string[] aColumnMembers, double[] aValues, ref double aValue);
```

| Parameter | Type |
| --- | --- |
| `Sender` | `object` |
| `aField` | [TsgcPivotField](TsgcPivotField.md) |
| `aRowMembers` | `string[]` |
| `aColumnMembers` | `string[]` |
| `aValues` | `double[]` |
| `aValue` | `double` |

