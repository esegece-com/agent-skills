# TsgcWSFileAuthorizationEvent

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

Delegate. Assign a method with this signature to the matching event.

```csharp
delegate void TsgcWSFileAuthorizationEvent(TsgcWSConnection Connection, TsgcWSMessageFile aMessage, ref string aFileName, ref bool Accept);
```

| Parameter | Type |
| --- | --- |
| `Connection` | [TsgcWSConnection](TsgcWSConnection.md) |
| `aMessage` | [TsgcWSMessageFile](TsgcWSMessageFile.md) |
| `aFileName` | `string` |
| `Accept` | `bool` |

