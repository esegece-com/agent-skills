# TsgcWSNegotiateAuthenticationEvent

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

Delegate. Assign a method with this signature to the matching event.

```csharp
delegate void TsgcWSNegotiateAuthenticationEvent(TsgcWSConnection Connection, string aPrincipal, ref bool Authenticated);
```

| Parameter | Type |
| --- | --- |
| `Connection` | [TsgcWSConnection](TsgcWSConnection.md) |
| `aPrincipal` | `string` |
| `Authenticated` | `bool` |

