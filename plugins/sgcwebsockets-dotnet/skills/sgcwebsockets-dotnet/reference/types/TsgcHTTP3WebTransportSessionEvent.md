# TsgcHTTP3WebTransportSessionEvent

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

Delegate. Assign a method with this signature to the matching event.

```csharp
delegate void TsgcHTTP3WebTransportSessionEvent(object Sender, TsgcQUICServerConnection aConnection, TsgcWebTransportSession aSession, ref bool aAccept);
```

| Parameter | Type |
| --- | --- |
| `Sender` | `object` |
| `aConnection` | [TsgcQUICServerConnection](TsgcQUICServerConnection.md) |
| `aSession` | [TsgcWebTransportSession](TsgcWebTransportSession.md) |
| `aAccept` | `bool` |

