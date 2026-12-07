# TsgcWSSubscribedEvent

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

Delegate. Assign a method with this signature to the matching event.

```csharp
delegate void TsgcWSSubscribedEvent(TsgcWSConnection Connection, long RequestId, long SubscriptionId);
```

| Parameter | Type |
| --- | --- |
| `Connection` | [TsgcWSConnection](TsgcWSConnection.md) |
| `RequestId` | `long` |
| `SubscriptionId` | `long` |

