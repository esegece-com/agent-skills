# TsgcWSPresencePublishMsgErrorEvent

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

Delegate. Assign a method with this signature to the matching event.

```csharp
delegate void TsgcWSPresencePublishMsgErrorEvent(TsgcWSConnection Connection, TsgcWSPresenceError aError, TsgcWSPresenceMsg aMsg, TsgcWSPresenceChannel aChannel, TsgcWSPresenceMember aMember);
```

| Parameter | Type |
| --- | --- |
| `Connection` | [TsgcWSConnection](TsgcWSConnection.md) |
| `aError` | [TsgcWSPresenceError](TsgcWSPresenceError.md) |
| `aMsg` | [TsgcWSPresenceMsg](TsgcWSPresenceMsg.md) |
| `aChannel` | [TsgcWSPresenceChannel](TsgcWSPresenceChannel.md) |
| `aMember` | [TsgcWSPresenceMember](TsgcWSPresenceMember.md) |

