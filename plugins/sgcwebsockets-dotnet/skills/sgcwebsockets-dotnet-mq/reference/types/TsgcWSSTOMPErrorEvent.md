# TsgcWSSTOMPErrorEvent

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

Delegate. Assign a method with this signature to the matching event.

```csharp
delegate void TsgcWSSTOMPErrorEvent(TsgcWSConnection Connection, string MessageText, string ContentType, int ContentLength, string ReceiptId, string RawHeaders);
```

| Parameter | Type |
| --- | --- |
| `Connection` | [TsgcWSConnection](TsgcWSConnection.md) |
| `MessageText` | `string` |
| `ContentType` | `string` |
| `ContentLength` | `int` |
| `ReceiptId` | `string` |
| `RawHeaders` | `string` |

