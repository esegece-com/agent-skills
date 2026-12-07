# TsgcWSChallengeEvent

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

Delegate. Assign a method with this signature to the matching event.

```csharp
delegate void TsgcWSChallengeEvent(TsgcWSConnection Connection, string AuthMethod, string Details, ref string Secret);
```

| Parameter | Type |
| --- | --- |
| `Connection` | [TsgcWSConnection](TsgcWSConnection.md) |
| `AuthMethod` | `string` |
| `Details` | `string` |
| `Secret` | `string` |

