# TsgcRichRenderer

kind: class
unit: sgcRichEdit_Render

## Properties

| Delphi | Type |
| --- | --- |
| `Layout: TsgcRichDocumentLayout (read-only)` | [TsgcRichDocumentLayout](./TsgcRichDocumentLayout.md) |
| `Scale: Double` | `Double` |
| `Tagged: Boolean` | `Boolean` |
| `SelectionRects: TsgcRichRects` | `TsgcRichRects` |
| `SelectionColor: TsgcUIColor` | `TsgcUIColor` |
| `CompositionRects: TsgcRichRects` | `TsgcRichRects` |
| `CaretRect: TsgcRichRect` | [TsgcRichRect](./TsgcRichRect.md) |
| `CaretVisible: Boolean` | `Boolean` |
| `CaretColor: TsgcUIColor` | `TsgcUIColor` |
| `SpellChecker: TsgcRichEditCommands` | [TsgcRichEditCommands](./TsgcRichEditCommands.md) |
| `ShowSpelling: Boolean` | `Boolean` |
| `ShowPageBreaks: Boolean` | `Boolean` |

## Methods

```pascal
procedure Paint(aCanvas: TsgcUICanvas; aOriginX, aOriginY, aViewTop, aViewHeight: Double);
procedure DrawParagraph(aCanvas: TsgcUICanvas; aLayout: TsgcRichParagraphLayout; aX, aY: Double; aFirstLine: Integer = 0; aLastLine: Integer = -1);
procedure DrawTable(aCanvas: TsgcUICanvas; aLayout: TsgcRichTableLayout; aX, aY: Double; aFirstRow: Integer = 0; aLastRow: Integer = -1);
procedure DrawFlow(aCanvas: TsgcUICanvas; aFlow: TsgcRichFlowLayout; aX, aY: Double);
procedure CloseTags(aCanvas: TsgcUICanvas);
procedure BeginArtifact(aCanvas: TsgcUICanvas; aKind: TsgcUIArtifactKind = uakLayout);
procedure EndArtifact(aCanvas: TsgcUICanvas);
function ImageOf(aImageId: Integer; var aImage: TsgcUIImage): Boolean;
procedure ClearImageCache;
```

