# TsgcWSUnknownAuthenticationEvent

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

Delegate. Assign a method with this signature to the matching event.

```csharp
delegate void TsgcWSUnknownAuthenticationEvent(TsgcWSConnection Connection, string AuthType, string AuthData, ref string aUser, ref string aPassword, ref bool Authenticated);
```

| Parameter | Type |
| --- | --- |
| `Connection` | [TsgcWSConnection](TsgcWSConnection.md) |
| `AuthType` | `string` |
| `AuthData` | `string` |
| `aUser` | `string` |
| `aPassword` | `string` |
| `Authenticated` | `bool` |

