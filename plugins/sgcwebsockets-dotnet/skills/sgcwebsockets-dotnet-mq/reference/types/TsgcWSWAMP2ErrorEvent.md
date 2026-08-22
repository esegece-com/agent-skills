# TsgcWSWAMP2ErrorEvent

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

Delegate. Assign a method with this signature to the matching event.

```csharp
delegate void TsgcWSWAMP2ErrorEvent(TsgcWSConnection Connection, long RequestType, long RequestId, string Details, string Error, string Arguments, string ArgumentsKw);
```

| Parameter | Type |
| --- | --- |
| `Connection` | [TsgcWSConnection](TsgcWSConnection.md) |
| `RequestType` | `long` |
| `RequestId` | `long` |
| `Details` | `string` |
| `Error` | `string` |
| `Arguments` | `string` |
| `ArgumentsKw` | `string` |

