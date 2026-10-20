# TsgcRichEditPageSource

namespace: esegece.sgcRichEdit
assembly: esegece.sgcRichEdit

## Properties

| Property | Type |
| --- | --- |
| `bool Active { get; }` | `bool` |
| `string Description { get; }` | `string` |
| `TsgcRichDocument Document { get; }` | [TsgcRichDocument](TsgcRichDocument.md) |
| `TsgcRichDocumentLayout Layout { get; }` | [TsgcRichDocumentLayout](TsgcRichDocumentLayout.md) |
| `int PageCount { get; }` | `int` |
| `TsgcRichFontRegistry Registry { get; }` | [TsgcRichFontRegistry](TsgcRichFontRegistry.md) |
| `TsgcRichRenderer Renderer { get; }` | [TsgcRichRenderer](TsgcRichRenderer.md) |
| `TsgcUIPageSettings Settings { get; }` | [TsgcUIPageSettings](TsgcUIPageSettings.md) |
| `int SliceCount { get; }` | `int` |
| `string Title { get; }` | `string` |

## Methods

| Method | Returns |
| --- | --- |
| `void BeginDocument(TsgcUIPageSettings aSettings)` | `void` |
| `void EndDocument()` | `void` |
| `TsgcRichPageSlice GetSlice(int aIndex)` | [TsgcRichPageSlice](TsgcRichPageSlice.md) |
| `double LayoutScale(double aNaturalWidth, double aNaturalHeight)` | `double` |
| `int PageFirstSlice(int aPage)` | `int` |
| `void RenderPage(int aIndex, TsgcUICanvas aCanvas, double aScale)` | `void` |

