# TsgcWSHTTPBeforeCreatePostStream

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

Delegate. Assign a method with this signature to the matching event.

```csharp
delegate void TsgcWSHTTPBeforeCreatePostStream(object Sender, TsgcWSConnection Connection, List<string> aHeaders, ref bool Accept);
```

| Parameter | Type |
| --- | --- |
| `Sender` | `object` |
| `Connection` | [TsgcWSConnection](TsgcWSConnection.md) |
| `aHeaders` | `List<string>` |
| `Accept` | `bool` |

