# TsgcCommandPaletteFilterEvent

namespace: esegece.sgcNavigation
assembly: esegece.sgcNavigation

Delegate. Assign a method with this signature to the matching event.

```csharp
delegate void TsgcCommandPaletteFilterEvent(object Sender, TsgcUICommandInfo aInfo, string aQuery, ref int aScore, ref bool aAccept);
```

| Parameter | Type |
| --- | --- |
| `Sender` | `object` |
| `aInfo` | [TsgcUICommandInfo](TsgcUICommandInfo.md) |
| `aQuery` | `string` |
| `aScore` | `int` |
| `aAccept` | `bool` |

