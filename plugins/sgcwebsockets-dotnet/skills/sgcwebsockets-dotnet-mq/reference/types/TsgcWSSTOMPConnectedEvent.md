# TsgcWSSTOMPConnectedEvent

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

Delegate. Assign a method with this signature to the matching event.

```csharp
delegate void TsgcWSSTOMPConnectedEvent(TsgcWSConnection Connection, string Version, string Server, string Session, string HeartBeat, string RawHeaders);
```

| Parameter | Type |
| --- | --- |
| `Connection` | [TsgcWSConnection](TsgcWSConnection.md) |
| `Version` | `string` |
| `Server` | `string` |
| `Session` | `string` |
| `HeartBeat` | `string` |
| `RawHeaders` | `string` |

