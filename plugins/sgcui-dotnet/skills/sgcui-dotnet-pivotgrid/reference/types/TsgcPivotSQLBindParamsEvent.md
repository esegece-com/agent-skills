# TsgcPivotSQLBindParamsEvent

namespace: esegece.sgcPivotGrid
assembly: esegece.sgcPivotGrid

Delegate. Assign a method with this signature to the matching event.

```csharp
delegate void TsgcPivotSQLBindParamsEvent(object Sender, DbCommand aCommand, TsgcPivotSQLParams aParams, ref bool aHandled);
```

| Parameter | Type |
| --- | --- |
| `Sender` | `object` |
| `aCommand` | `DbCommand` |
| `aParams` | [TsgcPivotSQLParams](TsgcPivotSQLParams.md) |
| `aHandled` | `bool` |

