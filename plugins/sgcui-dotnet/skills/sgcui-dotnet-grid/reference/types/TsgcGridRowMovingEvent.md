# TsgcGridRowMovingEvent

namespace: esegece.sgcGrid
assembly: esegece.sgcGrid

Delegate. Assign a method with this signature to the matching event.

```csharp
delegate void TsgcGridRowMovingEvent(object Sender, IList<string> aKeys, ref int aBefore, ref bool aAllow);
```

| Parameter | Type |
| --- | --- |
| `Sender` | `object` |
| `aKeys` | `IList<string>` |
| `aBefore` | `int` |
| `aAllow` | `bool` |

