# TsgcWSLBServerMessageEvent

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

Delegate. Assign a method with this signature to the matching event.

```csharp
delegate void TsgcWSLBServerMessageEvent(TsgcWSConnection Connection, string Text, ref bool Handled);
```

| Parameter | Type |
| --- | --- |
| `Connection` | [TsgcWSConnection](TsgcWSConnection.md) |
| `Text` | `string` |
| `Handled` | `bool` |

