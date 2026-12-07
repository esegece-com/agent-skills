# TsgcWSPresenceChannelInvitationEvent

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

Delegate. Assign a method with this signature to the matching event.

```csharp
delegate void TsgcWSPresenceChannelInvitationEvent(TsgcWSConnection Connection, TsgcWSPresenceMember aMember, TsgcWSPresenceChannel aChannel, ref bool Accept, ref int aErrorCode, ref string aErrorText);
```

| Parameter | Type |
| --- | --- |
| `Connection` | [TsgcWSConnection](TsgcWSConnection.md) |
| `aMember` | [TsgcWSPresenceMember](TsgcWSPresenceMember.md) |
| `aChannel` | [TsgcWSPresenceChannel](TsgcWSPresenceChannel.md) |
| `Accept` | `bool` |
| `aErrorCode` | `int` |
| `aErrorText` | `string` |

