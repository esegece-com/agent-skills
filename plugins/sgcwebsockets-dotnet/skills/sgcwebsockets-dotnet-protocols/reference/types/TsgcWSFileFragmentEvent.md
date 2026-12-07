# TsgcWSFileFragmentEvent

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

Delegate. Assign a method with this signature to the matching event.

```csharp
delegate void TsgcWSFileFragmentEvent(TsgcWSConnection Connection, TsgcWSMessageFile aMessage, ref bool Cancel);
```

| Parameter | Type |
| --- | --- |
| `Connection` | [TsgcWSConnection](TsgcWSConnection.md) |
| `aMessage` | [TsgcWSMessageFile](TsgcWSMessageFile.md) |
| `Cancel` | `bool` |

