# TsgcOnAuth2DeviceCodeEvent

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

Delegate. Assign a method with this signature to the matching event.

```csharp
delegate void TsgcOnAuth2DeviceCodeEvent(TsgcHTTP_OAuth2_Client Sender, string DeviceCode, string UserCode, string VerificationURI, string VerificationURIComplete, int ExpiresIn, int Interval);
```

| Parameter | Type |
| --- | --- |
| `Sender` | `TsgcHTTP_OAuth2_Client` |
| `DeviceCode` | `string` |
| `UserCode` | `string` |
| `VerificationURI` | `string` |
| `VerificationURIComplete` | `string` |
| `ExpiresIn` | `int` |
| `Interval` | `int` |

