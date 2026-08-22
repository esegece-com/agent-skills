# TsgcOnDPoPSignEvent

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

Delegate. Assign a method with this signature to the matching event.

```csharp
delegate void TsgcOnDPoPSignEvent(TsgcHTTP_OAuth2_Client Sender, string SigningInput, string Algorithm, string Signature, bool Handled);
```

| Parameter | Type |
| --- | --- |
| `Sender` | `TsgcHTTP_OAuth2_Client` |
| `SigningInput` | `string` |
| `Algorithm` | `string` |
| `Signature` | `string` |
| `Handled` | `bool` |

