# TsgcGRPCClientStreamEndEvent

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

Delegate. Assign a method with this signature to the matching event.

```csharp
delegate void TsgcGRPCClientStreamEndEvent(object Sender, TsgcGRPCStatusCode aStatusCode, string aStatusMessage, TsgcGRPCMetadata aTrailers);
```

| Parameter | Type |
| --- | --- |
| `Sender` | `object` |
| `aStatusCode` | [TsgcGRPCStatusCode](TsgcGRPCStatusCode.md) |
| `aStatusMessage` | `string` |
| `aTrailers` | [TsgcGRPCMetadata](TsgcGRPCMetadata.md) |

