# TsgcTURNChannelDataDiscardedEvent

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

Delegate. Assign a method with this signature to the matching event.

```csharp
delegate void TsgcTURNChannelDataDiscardedEvent(object Sender, TsgcSocketConnection Socket, TsgcTURNChannelData ChannelData, string Reason);
```

| Parameter | Type |
| --- | --- |
| `Sender` | `object` |
| `Socket` | [TsgcSocketConnection](TsgcSocketConnection.md) |
| `ChannelData` | [TsgcTURNChannelData](TsgcTURNChannelData.md) |
| `Reason` | `string` |

