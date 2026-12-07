# TsgcWSFragmentedEvent

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

Delegate. Assign a method with this signature to the matching event.

```csharp
delegate void TsgcWSFragmentedEvent(TsgcWSConnection Connection, MemoryStream Data, TOpcode OpCode, bool Continuation);
```

| Parameter | Type |
| --- | --- |
| `Connection` | [TsgcWSConnection](TsgcWSConnection.md) |
| `Data` | `MemoryStream` |
| `OpCode` | [TOpcode](TOpcode.md) |
| `Continuation` | `bool` |

