# TsgcWSErrorEvent

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

Delegate. Assign a method with this signature to the matching event.

```csharp
delegate void TsgcWSErrorEvent(TsgcWSConnection Connection, int MethodId, long RequestId, string Details, string Error, string Arguments, string ArgumentsKw);
```

| Parameter | Type |
| --- | --- |
| `Connection` | [TsgcWSConnection](TsgcWSConnection.md) |
| `MethodId` | `int` |
| `RequestId` | `long` |
| `Details` | `string` |
| `Error` | `string` |
| `Arguments` | `string` |
| `ArgumentsKw` | `string` |

