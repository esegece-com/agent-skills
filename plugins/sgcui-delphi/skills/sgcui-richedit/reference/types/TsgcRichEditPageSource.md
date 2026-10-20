# TsgcRichEditPageSource

kind: class
unit: sgcRichEdit_Print

## Properties

| Delphi | Type |
| --- | --- |
| `Document: TsgcRichDocument (read-only)` | [TsgcRichDocument](./TsgcRichDocument.md) |
| `Registry: TsgcRichFontRegistry (read-only)` | [TsgcRichFontRegistry](./TsgcRichFontRegistry.md) |
| `Layout: TsgcRichDocumentLayout (read-only)` | [TsgcRichDocumentLayout](./TsgcRichDocumentLayout.md) |
| `Renderer: TsgcRichRenderer (read-only)` | [TsgcRichRenderer](./TsgcRichRenderer.md) |
| `SliceCount: Integer (read-only)` | `Integer` |
| `Slices[aIndex: Integer]: TsgcRichPageSlice (read-only)` | [TsgcRichPageSlice](./TsgcRichPageSlice.md) |
| `Active: Boolean (read-only)` | `Boolean` |
| `PageCount: Integer (read-only)` | `Integer` |
| `Settings: TsgcUIPageSettings (read-only)` | [TsgcUIPageSettings](./TsgcUIPageSettings.md) |
| `Title: string (read-only)` | `string` |
| `Description: string (read-only)` | `string` |

## Methods

```pascal
constructor CreateSource(aDocument: TsgcRichDocument; aRegistry: TsgcRichFontRegistry);
function PageFirstSlice(aPage: Integer): Integer;
procedure BeginDocument(aSettings: TsgcUIPageSettings);
procedure EndDocument;
procedure RenderPage(aIndex: Integer; aCanvas: TsgcUICanvas; aScale: Double);
function RenderPageToImage(aIndex: Integer; aDPI: Double): TsgcUIImage;
function LayoutScale(aNaturalWidth, aNaturalHeight: Double): Double;
```

