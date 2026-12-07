# TsgcQUICServerStreamDataEvent

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

Delegate. Assign a method with this signature to the matching event.

```csharp
delegate void TsgcQUICServerStreamDataEvent(object Sender, TsgcQUICServerConnection aConnection, long aStreamId, bool aUnidirectional, byte[] aData);
```

| Parameter | Type |
| --- | --- |
| `Sender` | `object` |
| `aConnection` | [TsgcQUICServerConnection](TsgcQUICServerConnection.md) |
| `aStreamId` | `long` |
| `aUnidirectional` | `bool` |
| `aData` | `byte[]` |

