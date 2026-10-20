# TsgcGridCustomDrawCellEvent

namespace: esegece.sgcGrid
assembly: esegece.sgcGrid

Delegate. Assign a method with this signature to the matching event.

```csharp
delegate void TsgcGridCustomDrawCellEvent(object Sender, TsgcUICanvas aCanvas, int aRow, int aCol, int aLeft, int aTop, int aRight, int aBottom, TsgcGridCellDrawStates aState, ref bool aDefaultDraw);
```

| Parameter | Type |
| --- | --- |
| `Sender` | `object` |
| `aCanvas` | [TsgcUICanvas](TsgcUICanvas.md) |
| `aRow` | `int` |
| `aCol` | `int` |
| `aLeft` | `int` |
| `aTop` | `int` |
| `aRight` | `int` |
| `aBottom` | `int` |
| `aState` | [TsgcGridCellDrawStates](TsgcGridCellDrawStates.md) |
| `aDefaultDraw` | `bool` |

