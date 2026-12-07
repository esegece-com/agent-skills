# TsgcWSRPCAuthenticationEvent

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

Delegate. Assign a method with this signature to the matching event.

```csharp
delegate void TsgcWSRPCAuthenticationEvent(TsgcWSConnection Connection, string Method, string User, string Password, ref bool Authenticated);
```

| Parameter | Type |
| --- | --- |
| `Connection` | [TsgcWSConnection](TsgcWSConnection.md) |
| `Method` | `string` |
| `User` | `string` |
| `Password` | `string` |
| `Authenticated` | `bool` |

