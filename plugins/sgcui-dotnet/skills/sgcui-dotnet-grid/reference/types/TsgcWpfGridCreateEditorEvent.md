# TsgcWpfGridCreateEditorEvent

namespace: esegece.sgcGrid
assembly: esegece.sgcGrid.Wpf

Delegate. Assign a method with this signature to the matching event.

```csharp
delegate void TsgcWpfGridCreateEditorEvent(object Sender, int aRow, int aCol, TsgcGridEditorKind aKind, ref FrameworkElement aEditor);
```

| Parameter | Type |
| --- | --- |
| `Sender` | `object` |
| `aRow` | `int` |
| `aCol` | `int` |
| `aKind` | [TsgcGridEditorKind](TsgcGridEditorKind.md) |
| `aEditor` | `FrameworkElement` |

