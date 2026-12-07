# TsgcRateLimitOnStateChange

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

Delegate. Assign a method with this signature to the matching event.

```csharp
delegate void TsgcRateLimitOnStateChange(object Sender, string aKey, int aOldBucketSize, int aNewBucketSize);
```

| Parameter | Type |
| --- | --- |
| `Sender` | `object` |
| `aKey` | `string` |
| `aOldBucketSize` | `int` |
| `aNewBucketSize` | `int` |

