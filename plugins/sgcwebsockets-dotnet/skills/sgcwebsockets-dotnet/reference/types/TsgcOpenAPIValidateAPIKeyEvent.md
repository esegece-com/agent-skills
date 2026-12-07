# TsgcOpenAPIValidateAPIKeyEvent

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

Delegate. Assign a method with this signature to the matching event.

```csharp
delegate void TsgcOpenAPIValidateAPIKeyEvent(object Sender, string aScheme, string aName, string aLocation, string aKey, TsgcOpenAPIServerContext aContext, ref bool Valid);
```

| Parameter | Type |
| --- | --- |
| `Sender` | `object` |
| `aScheme` | `string` |
| `aName` | `string` |
| `aLocation` | `string` |
| `aKey` | `string` |
| `aContext` | [TsgcOpenAPIServerContext](TsgcOpenAPIServerContext.md) |
| `Valid` | `bool` |

