# TsgcWSPresencePublishMsgEvent

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

Delegate. Assign a method with this signature to the matching event.

```csharp
delegate void TsgcWSPresencePublishMsgEvent(TsgcWSConnection Connection, TsgcWSPresenceMsg aMsg, TsgcWSPresenceChannel aChannel, TsgcWSPresenceMember aMember);
```

| Parameter | Type |
| --- | --- |
| `Connection` | [TsgcWSConnection](TsgcWSConnection.md) |
| `aMsg` | [TsgcWSPresenceMsg](TsgcWSPresenceMsg.md) |
| `aChannel` | [TsgcWSPresenceChannel](TsgcWSPresenceChannel.md) |
| `aMember` | [TsgcWSPresenceMember](TsgcWSPresenceMember.md) |

