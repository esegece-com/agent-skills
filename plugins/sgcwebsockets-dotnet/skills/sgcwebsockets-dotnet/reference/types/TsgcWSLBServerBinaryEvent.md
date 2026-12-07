# TsgcWSLBServerBinaryEvent

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

Delegate. Assign a method with this signature to the matching event.

```csharp
delegate void TsgcWSLBServerBinaryEvent(TsgcWSConnection Connection, MemoryStream Data, ref bool Handled);
```

| Parameter | Type |
| --- | --- |
| `Connection` | [TsgcWSConnection](TsgcWSConnection.md) |
| `Data` | `MemoryStream` |
| `Handled` | `bool` |

