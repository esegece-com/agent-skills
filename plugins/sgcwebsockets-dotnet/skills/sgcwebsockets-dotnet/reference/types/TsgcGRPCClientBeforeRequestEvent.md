# TsgcGRPCClientBeforeRequestEvent

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

Delegate. Assign a method with this signature to the matching event.

```csharp
delegate void TsgcGRPCClientBeforeRequestEvent(object Sender, string aService, string aMethod, ref TsgcGRPCMetadata aMetadata);
```

| Parameter | Type |
| --- | --- |
| `Sender` | `object` |
| `aService` | `string` |
| `aMethod` | `string` |
| `aMetadata` | [TsgcGRPCMetadata](TsgcGRPCMetadata.md) |

