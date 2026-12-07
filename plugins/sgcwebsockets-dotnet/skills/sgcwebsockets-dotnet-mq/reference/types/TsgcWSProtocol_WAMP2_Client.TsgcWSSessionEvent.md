# TsgcWSSessionEvent

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

Delegate. Assign a method with this signature to the matching event.

```csharp
delegate void TsgcWSSessionEvent(TsgcWSConnection Connection, ref string aRealm, ref string aDetails);
```

| Parameter | Type |
| --- | --- |
| `Connection` | [TsgcWSConnection](TsgcWSConnection.md) |
| `aRealm` | `string` |
| `aDetails` | `string` |

