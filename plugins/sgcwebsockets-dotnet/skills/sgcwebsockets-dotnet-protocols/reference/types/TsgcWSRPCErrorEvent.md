# TsgcWSRPCErrorEvent

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

Delegate. Assign a method with this signature to the matching event.

```csharp
delegate void TsgcWSRPCErrorEvent(TsgcWSConnection Connection, string Id, int ErrorCode, string ErrorMessage, string ErrorData);
```

| Parameter | Type |
| --- | --- |
| `Connection` | [TsgcWSConnection](TsgcWSConnection.md) |
| `Id` | `string` |
| `ErrorCode` | `int` |
| `ErrorMessage` | `string` |
| `ErrorData` | `string` |

