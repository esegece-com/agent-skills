# TsgcGaugeBeforeWriteBackEvent

namespace: esegece.sgcGauges
assembly: esegece.sgcGauges

Delegate. Assign a method with this signature to the matching event.

```csharp
delegate void TsgcGaugeBeforeWriteBackEvent(object Sender, DataColumn aField, ref double aValue, ref bool aAllow);
```

| Parameter | Type |
| --- | --- |
| `Sender` | `object` |
| `aField` | `DataColumn` |
| `aValue` | `double` |
| `aAllow` | `bool` |

