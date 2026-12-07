# TsgcOpenAPIAuthenticateEvent

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

Delegate. Assign a method with this signature to the matching event.

```csharp
delegate void TsgcOpenAPIAuthenticateEvent(object Sender, string aOperationId, TsgcOpenAPIServerContext aContext, ref bool Authenticated);
```

| Parameter | Type |
| --- | --- |
| `Sender` | `object` |
| `aOperationId` | `string` |
| `aContext` | [TsgcOpenAPIServerContext](TsgcOpenAPIServerContext.md) |
| `Authenticated` | `bool` |

