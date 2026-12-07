# TsgcOnAuth2DeviceCode

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

Delegate. Assign a method with this signature to the matching event.

```csharp
delegate void TsgcOnAuth2DeviceCode(object Sender, string DeviceCode, string UserCode, string VerificationURI, string VerificationURIComplete, int ExpiresIn, int Interval);
```

| Parameter | Type |
| --- | --- |
| `Sender` | `object` |
| `DeviceCode` | `string` |
| `UserCode` | `string` |
| `VerificationURI` | `string` |
| `VerificationURIComplete` | `string` |
| `ExpiresIn` | `int` |
| `Interval` | `int` |

