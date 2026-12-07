# TsgcHTTP2ClientAuthorizationEvent

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

Delegate. Assign a method with this signature to the matching event.

```csharp
delegate void TsgcHTTP2ClientAuthorizationEvent(object Sender, TsgcHTTP2ConnectionClient Connection, ref string UserName, ref string Password, ref string Token, ref bool Handled);
```

| Parameter | Type |
| --- | --- |
| `Sender` | `object` |
| `Connection` | [TsgcHTTP2ConnectionClient](TsgcHTTP2ConnectionClient.md) |
| `UserName` | `string` |
| `Password` | `string` |
| `Token` | `string` |
| `Handled` | `bool` |

