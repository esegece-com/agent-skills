# TsgcOpenAPIBeforeRequestEvent

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

Delegate. Assign a method with this signature to the matching event.

```csharp
delegate void TsgcOpenAPIBeforeRequestEvent(object Sender, string aOperationId, TsgcOpenAPIServerContext aContext, ref bool Accept);
```

| Parameter | Type |
| --- | --- |
| `Sender` | `object` |
| `aOperationId` | `string` |
| `aContext` | [TsgcOpenAPIServerContext](TsgcOpenAPIServerContext.md) |
| `Accept` | `bool` |

