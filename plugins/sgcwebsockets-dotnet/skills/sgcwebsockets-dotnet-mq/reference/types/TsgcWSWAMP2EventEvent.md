# TsgcWSWAMP2EventEvent

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

Delegate. Assign a method with this signature to the matching event.

```csharp
delegate void TsgcWSWAMP2EventEvent(TsgcWSConnection Connection, long SubscriptionId, long PublicationId, string Details, string Arguments, string ArgumentsKw);
```

| Parameter | Type |
| --- | --- |
| `Connection` | [TsgcWSConnection](TsgcWSConnection.md) |
| `SubscriptionId` | `long` |
| `PublicationId` | `long` |
| `Details` | `string` |
| `Arguments` | `string` |
| `ArgumentsKw` | `string` |

