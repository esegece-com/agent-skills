# TsgcOpenAPIValidateBasicEvent

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

Delegate. Assign a method with this signature to the matching event.

```csharp
delegate void TsgcOpenAPIValidateBasicEvent(object Sender, string aUser, string aPassword, TsgcOpenAPIServerContext aContext, ref bool Valid);
```

| Parameter | Type |
| --- | --- |
| `Sender` | `object` |
| `aUser` | `string` |
| `aPassword` | `string` |
| `aContext` | [TsgcOpenAPIServerContext](TsgcOpenAPIServerContext.md) |
| `Valid` | `bool` |

