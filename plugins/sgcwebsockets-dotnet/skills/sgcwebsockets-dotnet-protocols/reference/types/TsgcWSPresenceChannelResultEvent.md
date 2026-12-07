# TsgcWSPresenceChannelResultEvent

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

Delegate. Assign a method with this signature to the matching event.

```csharp
delegate void TsgcWSPresenceChannelResultEvent(TsgcWSConnection Connection, TsgcWSPresenceMember aMember, TsgcWSPresenceChannel aChannel, bool Accept, TsgcWSPresenceError aError);
```

| Parameter | Type |
| --- | --- |
| `Connection` | [TsgcWSConnection](TsgcWSConnection.md) |
| `aMember` | [TsgcWSPresenceMember](TsgcWSPresenceMember.md) |
| `aChannel` | [TsgcWSPresenceChannel](TsgcWSPresenceChannel.md) |
| `Accept` | `bool` |
| `aError` | [TsgcWSPresenceError](TsgcWSPresenceError.md) |

