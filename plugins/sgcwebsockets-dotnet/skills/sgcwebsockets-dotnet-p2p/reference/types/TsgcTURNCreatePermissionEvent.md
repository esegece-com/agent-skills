# TsgcTURNCreatePermissionEvent

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

Delegate. Assign a method with this signature to the matching event.

```csharp
delegate void TsgcTURNCreatePermissionEvent(object Sender, TsgcSocketConnection Socket, TsgcSTUN_Message Message, TsgcTURN_ResponseCreatePermission CreatePermission);
```

| Parameter | Type |
| --- | --- |
| `Sender` | `object` |
| `Socket` | [TsgcSocketConnection](TsgcSocketConnection.md) |
| `Message` | [TsgcSTUN_Message](TsgcSTUN_Message.md) |
| `CreatePermission` | [TsgcTURN_ResponseCreatePermission](TsgcTURN_ResponseCreatePermission.md) |

