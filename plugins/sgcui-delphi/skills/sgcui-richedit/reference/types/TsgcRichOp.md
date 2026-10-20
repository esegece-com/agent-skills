# TsgcRichOp

kind: class
unit: sgcRichEdit_Ops

## Properties

| Delphi | Type |
| --- | --- |
| `Document: TsgcRichDocument (read-only)` | [TsgcRichDocument](./TsgcRichDocument.md) |
| `Path: TsgcRichPath (read-only)` | `TsgcRichPath` |

## Methods

```pascal
procedure GetRange(out aFirst, aRemoved, aInserted: Integer);
function Flags: TsgcRichOpFlags;
procedure Apply;
procedure Revert;
function Size: Integer;
```

