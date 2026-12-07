# TsgcOpenAPIValidationErrorEvent

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

Delegate. Assign a method with this signature to the matching event.

```csharp
delegate void TsgcOpenAPIValidationErrorEvent(object Sender, string aOperationId, List<string> aErrors, TsgcOpenAPIServerContext aContext, ref bool Continue);
```

| Parameter | Type |
| --- | --- |
| `Sender` | `object` |
| `aOperationId` | `string` |
| `aErrors` | `List<string>` |
| `aContext` | [TsgcOpenAPIServerContext](TsgcOpenAPIServerContext.md) |
| `Continue` | `bool` |

