# TsgcHTTP3ServerTunnelDataEvent

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

Delegate. Assign a method with this signature to the matching event.

```csharp
delegate void TsgcHTTP3ServerTunnelDataEvent(object Sender, TsgcQUICServerConnection aConnection, long aStreamId, byte[] aData);
```

| Parameter | Type |
| --- | --- |
| `Sender` | `object` |
| `aConnection` | [TsgcQUICServerConnection](TsgcQUICServerConnection.md) |
| `aStreamId` | `long` |
| `aData` | `byte[]` |

