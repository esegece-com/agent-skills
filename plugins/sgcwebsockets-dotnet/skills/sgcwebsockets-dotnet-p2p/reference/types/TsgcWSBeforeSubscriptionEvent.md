# TsgcWSBeforeSubscriptionEvent

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

Delegate. Assign a method with this signature to the matching event.

```csharp
delegate void TsgcWSBeforeSubscriptionEvent(TsgcWSConnection Connection, string Subscription, ref bool Accept);
```

| Parameter | Type |
| --- | --- |
| `Connection` | [TsgcWSConnection](TsgcWSConnection.md) |
| `Subscription` | `string` |
| `Accept` | `bool` |

