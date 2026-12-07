# TsgcWSRPCEvent

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

Delegate. Assign a method with this signature to the matching event.

```csharp
delegate void TsgcWSRPCEvent(TsgcWSConnection Connection, string ID, string Method, string Params);
```

| Parameter | Type |
| --- | --- |
| `Connection` | [TsgcWSConnection](TsgcWSConnection.md) |
| `ID` | `string` |
| `Method` | `string` |
| `Params` | `string` |

