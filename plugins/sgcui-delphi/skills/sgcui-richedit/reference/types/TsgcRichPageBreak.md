# TsgcRichPageBreak

kind: class
unit: sgcRichEdit_Model

## Properties

| Delphi | Type |
| --- | --- |
| `Document: TsgcRichDocument (read-only)` | [TsgcRichDocument](./TsgcRichDocument.md) |
| `Parent: TsgcRichBlockContainer (read-only)` | [TsgcRichBlockContainer](./TsgcRichBlockContainer.md) |
| `Index: Integer (read-only)` | `Integer` |
| `Kind: TsgcRichBlockKind (read-only)` | [TsgcRichBlockKind](./TsgcRichBlockKind.md) |
| `Version: Integer (read-only)` | `Integer` |

## Methods

```pascal
function Clone: TsgcRichBlock;
procedure Touch;
function Path: TsgcRichPath;
function ParentCell: TsgcRichTableCell;
function ParentTable: TsgcRichTable;
function Depth: Integer;
```

