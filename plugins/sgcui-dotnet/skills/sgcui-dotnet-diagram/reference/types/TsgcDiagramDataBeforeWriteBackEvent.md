# TsgcDiagramDataBeforeWriteBackEvent

namespace: esegece.sgcDiagram
assembly: esegece.sgcDiagram

Delegate. Assign a method with this signature to the matching event.

```csharp
delegate void TsgcDiagramDataBeforeWriteBackEvent(object Sender, TsgcDiagramDataTable aTable, string aId, TsgcDiagramDataWriteKind aKind, ref bool aAllow);
```

| Parameter | Type |
| --- | --- |
| `Sender` | `object` |
| `aTable` | [TsgcDiagramDataTable](TsgcDiagramDataTable.md) |
| `aId` | `string` |
| `aKind` | [TsgcDiagramDataWriteKind](TsgcDiagramDataWriteKind.md) |
| `aAllow` | `bool` |

