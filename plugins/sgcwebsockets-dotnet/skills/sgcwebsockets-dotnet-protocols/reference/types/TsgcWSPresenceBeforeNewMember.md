# TsgcWSPresenceBeforeNewMember

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

Delegate. Assign a method with this signature to the matching event.

```csharp
delegate void TsgcWSPresenceBeforeNewMember(TsgcWSConnection aConnection, TsgcWSPresenceMember aMember, ref bool Accept);
```

| Parameter | Type |
| --- | --- |
| `aConnection` | [TsgcWSConnection](TsgcWSConnection.md) |
| `aMember` | [TsgcWSPresenceMember](TsgcWSPresenceMember.md) |
| `Accept` | `bool` |

