# TsgcPivotGridRenderer

namespace: esegece.sgcPivotGrid
assembly: esegece.sgcPivotGrid

## Properties

| Property | Type |
| --- | --- |
| `TsgcPivotResult CurrentResult { get; }` | [TsgcPivotResult](TsgcPivotResult.md) |
| `TsgcPivotFormatRules FormatRules { get; set; }` | [TsgcPivotFormatRules](TsgcPivotFormatRules.md) |
| `string GrandTotalCaption { get; set; }` | `string` |
| `TsgcPivotCellStyleEvent OnGetCellStyle { get; set; }` | [TsgcPivotCellStyleEvent](TsgcPivotCellStyleEvent.md) |
| `TsgcPivotCellTextEvent OnGetCellText { get; set; }` | [TsgcPivotCellTextEvent](TsgcPivotCellTextEvent.md) |
| `TsgcPivotRenderOptions Options { get; set; }` | [TsgcPivotRenderOptions](TsgcPivotRenderOptions.md) |
| `string TotalCaption { get; set; }` | `string` |

## Methods

| Method | Returns |
| --- | --- |
| `string ColumnKey(TsgcPivotResult aResult, int aDataCol)` | `string` |
| `int ColumnLeft(TsgcPivotResult aResult, TsgcPivotRenderState aState, int aDataCol)` | `int` |
| `int ColumnWidth(TsgcPivotResult aResult, TsgcPivotRenderState aState, int aDataCol)` | `int` |
| `int ContentHeight(TsgcPivotResult aResult)` | `int` |
| `int ContentWidth(TsgcPivotResult aResult, TsgcPivotRenderState aState)` | `int` |
| `int FrozenHeight(TsgcPivotResult aResult)` | `int` |
| `int FrozenWidth(TsgcPivotResult aResult, TsgcPivotRenderState aState)` | `int` |
| `int HeaderRowCount(TsgcPivotResult aResult)` | `int` |
| `TsgcPivotHitInfo HitTest(TsgcPivotResult aResult, TsgcPivotRenderState aState, double aX, double aY)` | [TsgcPivotHitInfo](TsgcPivotHitInfo.md) |
| `void MeasurePrintLayout(TsgcPivotResult aResult, TsgcPivotRenderState aState, double aScale, out double aContentWidth, out double aContentHeight, out double aRowHeaderWidth, out double aColumnHeaderHeight)` | `void` |
| `void Render(TsgcPivotResult aResult, TsgcPivotRenderState aState, TsgcUICanvas aCanvas, int aWidth, int aHeight, double aScale)` | `void` |
| `void RenderPrintPage(TsgcPivotResult aResult, TsgcPivotRenderState aState, TsgcUICanvas aCanvas, int aWidth, int aHeight, double aScale, double aScrollX, double aScrollY)` | `void` |
| `int RowHeaderCount(TsgcPivotResult aResult)` | `int` |
| `string RowHeaderKey(int aIndex)` | `string` |
| `int RowHeaderWidth(TsgcPivotResult aResult, TsgcPivotRenderState aState, int aIndex)` | `int` |
| `void SaveToSVG(TsgcPivotResult aResult, TsgcPivotRenderState aState, Stream aStream, int aWidth, int aHeight, double aScale)` | `void` |
| `void SaveToSVG(TsgcPivotResult aResult, TsgcPivotRenderState aState, string aFileName, int aWidth, int aHeight, double aScale)` | `void` |
| `void SaveToSVG(TsgcPivotEngine aEngine, TsgcPivotRenderState aState, Stream aStream, int aWidth, int aHeight, double aScale)` | `void` |
| `void SaveToSVG(TsgcPivotEngine aEngine, TsgcPivotRenderState aState, string aFileName, int aWidth, int aHeight, double aScale)` | `void` |
| `bool VisibleRange(TsgcPivotResult aResult, TsgcPivotRenderState aState, int aWidth, int aHeight, double aScale, out int aFirstRow, out int aLastRow, out int aFirstCol, out int aLastCol)` | `bool` |

