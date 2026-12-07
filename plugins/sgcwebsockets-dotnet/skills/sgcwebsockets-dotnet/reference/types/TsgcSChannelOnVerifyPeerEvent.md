# TsgcSChannelOnVerifyPeerEvent

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

Delegate. Assign a method with this signature to the matching event.

```csharp
delegate void TsgcSChannelOnVerifyPeerEvent(object Sender, TsgcSChannelContext aContext, TsgcSChannelVerifyError aError, ref bool Accept);
```

| Parameter | Type |
| --- | --- |
| `Sender` | `object` |
| `aContext` | [TsgcSChannelContext](TsgcSChannelContext.md) |
| `aError` | [TsgcSChannelVerifyError](TsgcSChannelVerifyError.md) |
| `Accept` | `bool` |

