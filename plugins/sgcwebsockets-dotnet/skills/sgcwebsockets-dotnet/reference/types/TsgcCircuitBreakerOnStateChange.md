# TsgcCircuitBreakerOnStateChange

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

Delegate. Assign a method with this signature to the matching event.

```csharp
delegate void TsgcCircuitBreakerOnStateChange(object Sender, string aKey, TsgcCircuitState aOldState, TsgcCircuitState aNewState);
```

| Parameter | Type |
| --- | --- |
| `Sender` | `object` |
| `aKey` | `string` |
| `aOldState` | [TsgcCircuitState](TsgcCircuitState.md) |
| `aNewState` | [TsgcCircuitState](TsgcCircuitState.md) |

