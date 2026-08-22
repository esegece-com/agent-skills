# TsgcWSFragmentedEvent

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

Delegate. Assign a method with this signature to the matching event.

```csharp
delegate void TsgcWSFragmentedEvent(TsgcWSConnection Connection, byte[] Bytes, TOpcode OpCode, bool Continuation);
```

| Parameter | Type |
| --- | --- |
| `Connection` | [TsgcWSConnection](TsgcWSConnection.md) |
| `Bytes` | `byte[]` |
| `OpCode` | [TOpcode](TOpcode.md) |
| `Continuation` | `bool` |

