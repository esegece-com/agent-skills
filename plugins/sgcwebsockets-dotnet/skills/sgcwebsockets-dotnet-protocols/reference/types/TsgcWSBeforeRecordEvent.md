# TsgcWSBeforeRecordEvent

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

Delegate. Assign a method with this signature to the matching event.

```csharp
delegate void TsgcWSBeforeRecordEvent(TsgcWSConnection Connection, DataTable Dataset, string JSON, ref bool Handled);
```

| Parameter | Type |
| --- | --- |
| `Connection` | [TsgcWSConnection](TsgcWSConnection.md) |
| `Dataset` | `DataTable` |
| `JSON` | `string` |
| `Handled` | `bool` |

