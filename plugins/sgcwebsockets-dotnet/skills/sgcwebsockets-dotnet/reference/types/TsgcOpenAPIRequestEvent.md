# TsgcOpenAPIRequestEvent

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

Delegate. Assign a method with this signature to the matching event.

```csharp
delegate void TsgcOpenAPIRequestEvent(object Sender, string aOperationId, TsgcOpenAPIServerContext aContext, ref bool Handled);
```

| Parameter | Type |
| --- | --- |
| `Sender` | `object` |
| `aOperationId` | `string` |
| `aContext` | [TsgcOpenAPIServerContext](TsgcOpenAPIServerContext.md) |
| `Handled` | `bool` |

