# TsgcRichFlowLayout

kind: class
unit: sgcRichEdit_Layout

## Properties

| Delphi | Type |
| --- | --- |
| `Owner: TsgcRichDocumentLayout (read-only)` | [TsgcRichDocumentLayout](./TsgcRichDocumentLayout.md) |
| `Container: TsgcRichBlockContainer (read-only)` | [TsgcRichBlockContainer](./TsgcRichBlockContainer.md) |
| `Depth: Integer (read-only)` | `Integer` |
| `Width: Double (read-only)` | `Double` |
| `Count: Integer (read-only)` | `Integer` |
| `LiveCount: Integer (read-only)` | `Integer` |

## Methods

```pascal
procedure Reset;
procedure Splice(aIndex, aRemoved, aInserted: Integer);
procedure SetWidth(aWidth: Double);
function Ensure(aIndex: Integer): TObject;
procedure EnsureAll;
function LayoutOf(aIndex: Integer): TObject;
function IsExact(aIndex: Integer): Boolean;
function BlockTop(aIndex: Integer): Double;
function BlockHeight(aIndex: Integer): Double;
function IndexAtY(aY: Double): Integer;
function Height: Double;
```

