# TsgcWSPresenceBeforeSendMembersEvent

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

Delegate. Assign a method with this signature to the matching event.

```csharp
delegate void TsgcWSPresenceBeforeSendMembersEvent(TsgcWSConnection Connection, TsgcWSPresenceChannel aChannel, TsgcWSPresenceMember aMember, ref bool Accept);
```

| Parameter | Type |
| --- | --- |
| `Connection` | [TsgcWSConnection](TsgcWSConnection.md) |
| `aChannel` | [TsgcWSPresenceChannel](TsgcWSPresenceChannel.md) |
| `aMember` | [TsgcWSPresenceMember](TsgcWSPresenceMember.md) |
| `Accept` | `bool` |

