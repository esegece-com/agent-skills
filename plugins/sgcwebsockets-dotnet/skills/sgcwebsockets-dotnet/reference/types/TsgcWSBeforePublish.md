# TsgcWSBeforePublish

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

Delegate. Assign a method with this signature to the matching event.

```csharp
delegate void TsgcWSBeforePublish(TsgcWSConnection Connection, string aChannel, ref string aText, ref bool Accept);
```

| Parameter | Type |
| --- | --- |
| `Connection` | [TsgcWSConnection](TsgcWSConnection.md) |
| `aChannel` | `string` |
| `aText` | `string` |
| `Accept` | `bool` |

