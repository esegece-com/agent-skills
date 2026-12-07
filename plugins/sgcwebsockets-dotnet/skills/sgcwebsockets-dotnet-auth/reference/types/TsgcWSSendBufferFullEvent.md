# TsgcWSSendBufferFullEvent

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

Delegate. Assign a method with this signature to the matching event.

```csharp
delegate void TsgcWSSendBufferFullEvent(TsgcWSConnection Connection, int QueueSize, ref bool DropMessage);
```

| Parameter | Type |
| --- | --- |
| `Connection` | [TsgcWSConnection](TsgcWSConnection.md) |
| `QueueSize` | `int` |
| `DropMessage` | `bool` |

