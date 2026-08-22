# TsgcWSSGCRPCErrorEvent

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

Delegate. Assign a method with this signature to the matching event.

```csharp
delegate void TsgcWSSGCRPCErrorEvent(TsgcWSConnection Connection, string RPC_ID, int ErrorCode, string ErrorMessage, string ErrorData);
```

| Parameter | Type |
| --- | --- |
| `Connection` | [TsgcWSConnection](TsgcWSConnection.md) |
| `RPC_ID` | `string` |
| `ErrorCode` | `int` |
| `ErrorMessage` | `string` |
| `ErrorData` | `string` |

