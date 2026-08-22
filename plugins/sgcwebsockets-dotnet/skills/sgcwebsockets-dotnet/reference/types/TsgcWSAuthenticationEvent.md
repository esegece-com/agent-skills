# TsgcWSAuthenticationEvent

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

Delegate. Assign a method with this signature to the matching event.

```csharp
delegate void TsgcWSAuthenticationEvent(TsgcWSConnection Connection, string User, string Password, bool Authenticated);
```

| Parameter | Type |
| --- | --- |
| `Connection` | [TsgcWSConnection](TsgcWSConnection.md) |
| `User` | `string` |
| `Password` | `string` |
| `Authenticated` | `bool` |

