# TsgcWSSGCServerRPCAuthenticationEvent

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

Delegate. Assign a method with this signature to the matching event.

```csharp
delegate void TsgcWSSGCServerRPCAuthenticationEvent(TsgcWSConnection Connection, string Method, string User, string Password, bool Authenticated);
```

| Parameter | Type |
| --- | --- |
| `Connection` | [TsgcWSConnection](TsgcWSConnection.md) |
| `Method` | `string` |
| `User` | `string` |
| `Password` | `string` |
| `Authenticated` | `bool` |

