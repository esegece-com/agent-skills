# TsgcCodeView

kind: class
unit: sgcRichEdit_Code_View

## Properties

| Delphi | Type |
| --- | --- |
| `Buffer: TsgcCodeBuffer (read-only)` | [TsgcCodeBuffer](./TsgcCodeBuffer.md) |
| `Engine: TsgcCodeHighlightEngine (read-only)` | [TsgcCodeHighlightEngine](./TsgcCodeHighlightEngine.md) |
| `Folding: TsgcCodeFolding (read-only)` | [TsgcCodeFolding](./TsgcCodeFolding.md) |
| `FontName: string` | `string` |
| `FontSize: Double` | `Double` |
| `Zoom: Double` | `Double` |
| `Scale: Double` | `Double` |
| `FontRegistry: TsgcRichFontRegistry` | [TsgcRichFontRegistry](./TsgcRichFontRegistry.md) |
| `Width: Integer` | `Integer` |
| `Height: Integer` | `Integer` |
| `ScrollX: Double` | `Double` |
| `ScrollY: Double` | `Double` |
| `Selection: TsgcCodeSelection` | [TsgcCodeSelection](./TsgcCodeSelection.md) |
| `Focused: Boolean` | `Boolean` |
| `CaretOn: Boolean` | `Boolean` |
| `Overwrite: Boolean` | `Boolean` |
| `TabSize: Integer` | `Integer` |
| `Composition: TsgcCodeString` | `TsgcCodeString` |
| `CompositionAttrs: TsgcRichBytes` | `TsgcRichBytes` |
| `CompositionCursor: Integer` | `Integer` |
| `BracketA: TsgcCodePos` | [TsgcCodePos](./TsgcCodePos.md) |
| `BracketB: TsgcCodePos` | [TsgcCodePos](./TsgcCodePos.md) |
| `Search: TsgcCodeSearch` | [TsgcCodeSearch](./TsgcCodeSearch.md) |
| `ShowMatches: Boolean` | `Boolean` |
| `CurrentMatch: TsgcCodeMatch` | [TsgcCodeMatch](./TsgcCodeMatch.md) |
| `HoverRegion: Integer` | `Integer` |
| `ShowLineNumbers: Boolean` | `Boolean` |
| `ShowFolding: Boolean` | `Boolean` |
| `HighlightCurrentLine: Boolean` | `Boolean` |
| `ShowWhitespace: Boolean` | `Boolean` |
| `Colors: TsgcCodeColors (read-only)` | [TsgcCodeColors](./TsgcCodeColors.md) |

## Events

| Delphi | Type |
| --- | --- |
| `OnGetTokenStyle: TsgcCodeTokenStyleEvent` | [TsgcCodeTokenStyleEvent](./TsgcCodeTokenStyleEvent.md) |
| `OnInvalidate: TNotifyEvent` | `TNotifyEvent` |

## Methods

```pascal
procedure UpdateMetrics;
function LineHeight: Double;
function CellWidth: Double;
function GutterWidth: Double;
function FontPixels: Double;
function Monospaced: Boolean;
procedure SetBounds(aWidth, aHeight: Integer);
function TopRow: Integer;
function VisibleRows: Integer;
function MaxScrollX: Double;
function MaxScrollY: Double;
procedure EnsureVisible(const aPos: TsgcCodePos; aCenter: Boolean);
procedure LinesChanged(aFirst, aOldCount, aNewCount: Integer);
function Idle(aBudgetMs: Integer): Boolean;
procedure Paint(aCanvas: TsgcUICanvas);
procedure PaintCaret(aCanvas: TsgcUICanvas);
function CaretRect: TsgcUIRect;
function PosToPoint(const aPos: TsgcCodePos; out aX, aY: Double): Boolean;
function RowRect(aRow: Integer): TsgcUIRect;
function HitTest(aX, aY: Double): TsgcCodeHit;
procedure RenderPNG(aStream: TStream; aWidth, aHeight: Integer; aScale: Double);
procedure RenderSVG(aStream: TStream; aWidth, aHeight: Integer; aScale: Double);
```

