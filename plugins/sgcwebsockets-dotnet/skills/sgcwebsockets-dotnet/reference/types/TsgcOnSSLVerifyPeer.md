# TsgcOnSSLVerifyPeer

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

Delegate. Assign a method with this signature to the matching event.

```csharp
delegate void TsgcOnSSLVerifyPeer(object Sender, TsgcSSLCertificate Certificate, bool AOk, int ADepth, int AError, ref bool Accept);
```

| Parameter | Type |
| --- | --- |
| `Sender` | `object` |
| `Certificate` | [TsgcSSLCertificate](TsgcSSLCertificate.md) |
| `AOk` | `bool` |
| `ADepth` | `int` |
| `AError` | `int` |
| `Accept` | `bool` |

