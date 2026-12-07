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
| `aError` | `TsgcWSPresenceError` |
| `aMsg` | `TsgcWSPresenceMsg` |
| `aChannel` | `TsgcWSPresenceChannel` |
| `aMember` | `TsgcWSPresenceMember` |

