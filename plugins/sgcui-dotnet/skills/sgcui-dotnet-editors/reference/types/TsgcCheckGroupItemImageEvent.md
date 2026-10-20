# TsgcCheckGroupItemImageEvent

namespace: esegece.sgcEditors
assembly: esegece.sgcEditors

Delegate. Assign a method with this signature to the matching event.

```csharp
delegate bool TsgcCheckGroupItemImageEvent(object Sender, TsgcCheckGroupItem aItem, int aImageIndex, int aWidth, int aHeight, out TsgcUIARGBBuffer aImage);
```

| Parameter | Type |
| --- | --- |
| `Sender` | `object` |
| `aItem` | [TsgcCheckGroupItem](TsgcCheckGroupItem.md) |
| `aImageIndex` | `int` |
| `aWidth` | `int` |
| `aHeight` | `int` |
| `aImage` | [TsgcUIARGBBuffer](TsgcUIARGBBuffer.md) |

