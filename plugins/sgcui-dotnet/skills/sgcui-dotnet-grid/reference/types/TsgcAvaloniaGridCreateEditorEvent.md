# TsgcAvaloniaGridCreateEditorEvent

namespace: esegece.sgcGrid
assembly: esegece.sgcGrid.Avalonia

Delegate. Assign a method with this signature to the matching event.

```csharp
delegate void TsgcAvaloniaGridCreateEditorEvent(object Sender, int aRow, int aCol, TsgcGridEditorKind aKind, ref Control aEditor);
```

| Parameter | Type |
| --- | --- |
| `Sender` | `object` |
| `aRow` | `int` |
| `aCol` | `int` |
| `aKind` | [TsgcGridEditorKind](TsgcGridEditorKind.md) |
| `aEditor` | `Control` |

