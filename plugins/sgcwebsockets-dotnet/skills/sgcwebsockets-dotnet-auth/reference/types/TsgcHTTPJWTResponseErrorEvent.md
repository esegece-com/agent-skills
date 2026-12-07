# TsgcHTTPJWTResponseErrorEvent

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

Delegate. Assign a method with this signature to the matching event.

```csharp
delegate void TsgcHTTPJWTResponseErrorEvent(object Sender, TsgcWSConnection aConnection, ref int aResponseCode, ref string aResponseText, ref List<string> aHeaders);
```

| Parameter | Type |
| --- | --- |
| `Sender` | `object` |
| `aConnection` | [TsgcWSConnection](TsgcWSConnection.md) |
| `aResponseCode` | `int` |
| `aResponseText` | `string` |
| `aHeaders` | `List<string>` |

