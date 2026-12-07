# TsgcAMQPAuthenticationEvent

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

Delegate. Assign a method with this signature to the matching event.

```csharp
delegate void TsgcAMQPAuthenticationEvent(object Sender, TsgcAMQPAuthentications aMechanisms, ref TsgcAMQPAuthentication Mechanism, ref string User, ref string Password);
```

| Parameter | Type |
| --- | --- |
| `Sender` | `object` |
| `aMechanisms` | [TsgcAMQPAuthentications](TsgcAMQPAuthentications.md) |
| `Mechanism` | [TsgcAMQPAuthentication](TsgcAMQPAuthentication.md) |
| `User` | `string` |
| `Password` | `string` |

