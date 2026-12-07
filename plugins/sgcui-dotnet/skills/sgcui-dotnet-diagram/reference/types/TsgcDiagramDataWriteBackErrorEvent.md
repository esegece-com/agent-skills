# TsgcDiagramDataWriteBackErrorEvent

namespace: esegece.sgcDiagram
assembly: esegece.sgcDiagram

Delegate. Assign a method with this signature to the matching event.

```csharp
delegate void TsgcDiagramDataWriteBackErrorEvent(object Sender, TsgcDiagramDataTable aTable, string aId, TsgcDiagramDataWriteKind aKind, Exception E, ref bool aHandled);
```

| Parameter | Type |
| --- | --- |
| `Sender` | `object` |
| `aTable` | [TsgcDiagramDataTable](TsgcDiagramDataTable.md) |
| `aId` | `string` |
| `aKind` | [TsgcDiagramDataWriteKind](TsgcDiagramDataWriteKind.md) |
| `E` | `Exception` |
| `aHandled` | `bool` |

