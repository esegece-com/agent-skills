# TsgcWSSGCServerRPCEvent

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

Delegate. Assign a method with this signature to the matching event.

```csharp
delegate void TsgcWSSGCServerRPCEvent(TsgcWSConnection Connection, string RPC_ID, string Method, string Params);
```

| Parameter | Type |
| --- | --- |
| `Connection` | [TsgcWSConnection](TsgcWSConnection.md) |
| `RPC_ID` | `string` |
| `Method` | `string` |
| `Params` | `string` |

