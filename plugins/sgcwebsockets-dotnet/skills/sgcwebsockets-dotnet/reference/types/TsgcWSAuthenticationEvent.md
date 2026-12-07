# TsgcWSAuthenticationEvent

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

Delegate. Assign a method with this signature to the matching event.

```csharp
delegate void TsgcWSAuthenticationEvent(TsgcWSConnection Connection, string aUser, string aPassword, ref bool Authenticated);
```

| Parameter | Type |
| --- | --- |
| `Connection` | [TsgcWSConnection](TsgcWSConnection.md) |
| `aUser` | `string` |
| `aPassword` | `string` |
| `Authenticated` | `bool` |

