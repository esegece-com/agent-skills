# TsgcWSMQTTAuthEvent

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

Delegate. Assign a method with this signature to the matching event.

```csharp
delegate void TsgcWSMQTTAuthEvent(TsgcWSConnection Connection, int ReasonCode, string ReasonName, TsgcWSMQTTAUTHProperties AuthProperties);
```

| Parameter | Type |
| --- | --- |
| `Connection` | [TsgcWSConnection](TsgcWSConnection.md) |
| `ReasonCode` | `int` |
| `ReasonName` | `string` |
| `AuthProperties` | [TsgcWSMQTTAUTHProperties](TsgcWSMQTTAUTHProperties.md) |

