# TsgcSTUNRequestAuthorizationEvent

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

Delegate. Assign a method with this signature to the matching event.

```csharp
delegate void TsgcSTUNRequestAuthorizationEvent(object Sender, TsgcSTUN_Message Request, string Username, string Realm, string Password);
```

| Parameter | Type |
| --- | --- |
| `Sender` | `object` |
| `Request` | [TsgcSTUN_Message](TsgcSTUN_Message.md) |
| `Username` | `string` |
| `Realm` | `string` |
| `Password` | `string` |

