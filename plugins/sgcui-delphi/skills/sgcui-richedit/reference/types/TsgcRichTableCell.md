# TsgcRichTableCell

kind: class
unit: sgcRichEdit_Model

## Properties

| Delphi | Type |
| --- | --- |
| `Row: TsgcRichTableRow (read-only)` | [TsgcRichTableRow](./TsgcRichTableRow.md) |
| `Blocks: TsgcRichBlockContainer (read-only)` | [TsgcRichBlockContainer](./TsgcRichBlockContainer.md) |
| `ColSpan: Integer (read-only)` | `Integer` |
| `RowSpan: Integer (read-only)` | `Integer` |
| `Covered: Boolean (read-only)` | `Boolean` |
| `Padding[aSide: TsgcRichSide]: Double` | `Double` |
| `Borders[aSide: TsgcRichSide]: TsgcRichBorder` | [TsgcRichBorder](./TsgcRichBorder.md) |
| `Background: TsgcUIColor` | `TsgcUIColor` |
| `VertAlign: TsgcRichVertAlign` | [TsgcRichVertAlign](./TsgcRichVertAlign.md) |
| `Direction: TsgcRichDirection` | [TsgcRichDirection](./TsgcRichDirection.md) |

## Methods

```pascal
procedure AssignFormat(aSource: TsgcRichTableCell);
function Table: TsgcRichTable;
function ColIndex: Integer;
```

