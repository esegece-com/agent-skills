# TsgcWSSGCServerBeforeSubscriptionEvent

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

Delegate. Assign a method with this signature to the matching event.

```csharp
delegate void TsgcWSSGCServerBeforeSubscriptionEvent(TsgcWSConnection Connection, string Channel, bool Accept);
```

| Parameter | Type |
| --- | --- |
| `Connection` | [TsgcWSConnection](TsgcWSConnection.md) |
| `Channel` | `string` |
| `Accept` | `bool` |

