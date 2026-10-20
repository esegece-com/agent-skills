# TsgcRichDocumentLayout

kind: class
unit: sgcRichEdit_Layout

## Properties

| Delphi | Type |
| --- | --- |
| `Document: TsgcRichDocument (read-only)` | `TsgcRichDocument` |
| `Registry: TsgcRichFontRegistry (read-only)` | `TsgcRichFontRegistry` |
| `Root: TsgcRichFlowLayout (read-only)` | `TsgcRichFlowLayout` |
| `Width: Double` | `Double` |
| `LayoutCount: Integer (read-only)` | `Integer` |
| `CacheLimit: Integer` | `Integer` |

## Methods

```pascal
procedure Invalidate;
procedure ApplyChange(Sender: TObject; const aChange: TsgcRichChange);
procedure LayoutAll;
function VisibleRange(aTop, aHeight: Double; out aFirst, aLast: Integer): Boolean;
function IdleLayout(aMilliseconds: Integer; var aScrollY: Double): Boolean;
function Height: Double;
function ParagraphLayoutOf(aParagraph: TsgcRichParagraph; out aX, aY: Double): TsgcRichParagraphLayout;
function TableLayoutOf(aTable: TsgcRichTable; out aX, aY: Double) : TsgcRichTableLayout;
function BlockRect(aBlock: TsgcRichBlock): TsgcRichRect;
function CellRect(aTable: TsgcRichTable; aRow, aCol: Integer): TsgcRichRect;
function PosToCaretRect(const aPos: TsgcRichPos): TsgcRichRect;
function LineRect(const aPos: TsgcRichPos): TsgcRichRect;
function PointToPos(aX, aY: Double): TsgcRichPos;
function SelectionRects(const aSelection: TsgcRichSelection): TsgcRichRects;
```

