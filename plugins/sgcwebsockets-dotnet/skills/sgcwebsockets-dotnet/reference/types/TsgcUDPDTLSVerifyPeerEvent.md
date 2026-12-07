# TsgcUDPDTLSVerifyPeerEvent

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

Delegate. Assign a method with this signature to the matching event.

```csharp
delegate bool TsgcUDPDTLSVerifyPeerEvent(object Sender, TsgcX509Certificate Certificate, bool AOk, int ADepth, int AError);
```

| Parameter | Type |
| --- | --- |
| `Sender` | `object` |
| `Certificate` | [TsgcX509Certificate](TsgcX509Certificate.md) |
| `AOk` | `bool` |
| `ADepth` | `int` |
| `AError` | `int` |

