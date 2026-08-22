# TsgcWSSTOMPMessageEvent

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

Delegate. Assign a method with this signature to the matching event.

```csharp
delegate void TsgcWSSTOMPMessageEvent(TsgcWSConnection Connection, string MessageText, string Destination, string MessageId, string Subscription, string ACK, string ContentType, string RawHeaders);
```

| Parameter | Type |
| --- | --- |
| `Connection` | [TsgcWSConnection](TsgcWSConnection.md) |
| `MessageText` | `string` |
| `Destination` | `string` |
| `MessageId` | `string` |
| `Subscription` | `string` |
| `ACK` | `string` |
| `ContentType` | `string` |
| `RawHeaders` | `string` |

