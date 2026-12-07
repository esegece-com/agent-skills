# TsgcSTUNRequestAuthorizationEvent

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

Delegate. Assign a method with this signature to the matching event.

```csharp
delegate void TsgcSTUNRequestAuthorizationEvent(object Sender, TsgcSTUN_Message aRequest, string aUsername, string aRealm, ref string Password);
```

| Parameter | Type |
| --- | --- |
| `Sender` | `object` |
| `aRequest` | [TsgcSTUN_Message](TsgcSTUN_Message.md) |
| `aUsername` | `string` |
| `aRealm` | `string` |
| `Password` | `string` |

