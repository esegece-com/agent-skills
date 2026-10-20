# TsgcRichBlockContainer

kind: class
unit: sgcRichEdit_Model

## Properties

| Delphi | Type |
| --- | --- |
| `Document: TsgcRichDocument (read-only)` | `TsgcRichDocument` |
| `Cell: TsgcRichTableCell (read-only)` | `TsgcRichTableCell` |
| `Count: Integer (read-only)` | `Integer` |
| `Blocks[aIndex: Integer]: TsgcRichBlock (read-only)` | `TsgcRichBlock` |

## Methods

```pascal
procedure Clear;
function AddParagraph(const aStyle: TsgcRichString = ''): TsgcRichParagraph;
function AddTable(aRows, aCols: Integer): TsgcRichTable;
function AddPageBreak: TsgcRichPageBreak;
procedure InsertBlock(aIndex: Integer; aBlock: TsgcRichBlock);
function ExtractBlock(aIndex: Integer): TsgcRichBlock;
procedure DeleteBlock(aIndex: Integer);
function IndexOf(aBlock: TsgcRichBlock): Integer;
```

