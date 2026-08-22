# TsgcWSWAMP2ResultEvent

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

Delegate. Assign a method with this signature to the matching event.

```csharp
delegate void TsgcWSWAMP2ResultEvent(TsgcWSConnection Connection, long RequestId, string Details, string Arguments, string ArgumentsKw);
```

| Parameter | Type |
| --- | --- |
| `Connection` | [TsgcWSConnection](TsgcWSConnection.md) |
| `RequestId` | `long` |
| `Details` | `string` |
| `Arguments` | `string` |
| `ArgumentsKw` | `string` |

