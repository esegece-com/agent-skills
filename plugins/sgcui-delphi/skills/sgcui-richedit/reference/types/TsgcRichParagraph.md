# TsgcRichParagraph

kind: class
unit: sgcRichEdit_Model

## Properties

| Delphi | Type |
| --- | --- |
| `Text: TsgcRichString (read-only)` | `TsgcRichString` |
| `Length: Integer (read-only)` | `Integer` |
| `RunCount: Integer (read-only)` | `Integer` |
| `Runs[aIndex: Integer]: TsgcRichRun (read-only)` | [TsgcRichRun](./TsgcRichRun.md) |
| `InlineCount: Integer (read-only)` | `Integer` |
| `Inlines[aIndex: Integer]: TsgcRichInline (read-only)` | [TsgcRichInline](./TsgcRichInline.md) |
| `ParaFormat: Integer` | `Integer` |
| `MarkFormat: Integer` | `Integer` |
| `Style: TsgcRichString` | `TsgcRichString` |
| `ListId: Integer (read-only)` | `Integer` |
| `ListLevel: Integer (read-only)` | `Integer` |
| `ListNumber: Integer (read-only)` | `Integer` |
| `ListMarker: TsgcRichString (read-only)` | `TsgcRichString` |
| `Document: TsgcRichDocument (read-only)` | [TsgcRichDocument](./TsgcRichDocument.md) |
| `Parent: TsgcRichBlockContainer (read-only)` | [TsgcRichBlockContainer](./TsgcRichBlockContainer.md) |
| `Index: Integer (read-only)` | `Integer` |
| `Kind: TsgcRichBlockKind (read-only)` | [TsgcRichBlockKind](./TsgcRichBlockKind.md) |
| `Version: Integer (read-only)` | `Integer` |

## Methods

```pascal
function Clone: TsgcRichBlock;
procedure InsertText(aOffset: Integer; const aText: TsgcRichString; aCharFormat: Integer; aLink: Integer = 0);
procedure AppendText(const aText: TsgcRichString; aCharFormat: Integer = 0; aLink: Integer = 0);
procedure InsertInline(aOffset: Integer; aInline: TsgcRichInline; aCharFormat: Integer = 0; aLink: Integer = 0);
function AppendImage(aImageId: Integer; aWidth, aHeight: Double; const aAlt: TsgcRichString = ''; aCharFormat: Integer = 0) : TsgcRichInline;
procedure DeleteText(aOffset, aLength: Integer);
procedure SetCharFormat(aStart, aLength, aCharFormat: Integer);
procedure SetLink(aStart, aLength, aLink: Integer);
function Split(aOffset: Integer): TsgcRichParagraph;
procedure Append(aSource: TsgcRichParagraph);
function RunAt(aOffset: Integer; aUpstream: Boolean = False): Integer;
function CharFormatAt(aOffset: Integer): Integer;
function InlineAt(aOffset: Integer): TsgcRichInline;
function InlineIndexAt(aOffset: Integer): Integer;
procedure SetList(aListId, aLevel: Integer);
procedure Touch;
function Path: TsgcRichPath;
function ParentCell: TsgcRichTableCell;
function ParentTable: TsgcRichTable;
function Depth: Integer;
```

