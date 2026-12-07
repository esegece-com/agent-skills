# TsgcOnDPoPSignEvent

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

Delegate. Assign a method with this signature to the matching event.

```csharp
delegate void TsgcOnDPoPSignEvent(object Sender, string SigningInput, string Algorithm, ref string Signature, ref bool Handled);
```

| Parameter | Type |
| --- | --- |
| `Sender` | `object` |
| `SigningInput` | `string` |
| `Algorithm` | `string` |
| `Signature` | `string` |
| `Handled` | `bool` |

