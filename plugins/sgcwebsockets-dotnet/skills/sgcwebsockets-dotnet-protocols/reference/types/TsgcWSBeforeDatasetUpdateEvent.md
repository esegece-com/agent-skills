# TsgcWSBeforeDatasetUpdateEvent

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

Delegate. Assign a method with this signature to the matching event.

```csharp
delegate void TsgcWSBeforeDatasetUpdateEvent(TsgcWSConnection Connection, string JSON, ref bool Handled);
```

| Parameter | Type |
| --- | --- |
| `Connection` | [TsgcWSConnection](TsgcWSConnection.md) |
| `JSON` | `string` |
| `Handled` | `bool` |

