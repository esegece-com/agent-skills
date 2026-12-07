# TsgcGridRenderer

namespace: esegece.sgcGrid
assembly: esegece.sgcGrid

## Properties

| Property | Type |
| --- | --- |
| `TsgcGridBands Bands { get; set; }` | [TsgcGridBands](TsgcGridBands.md) |
| `TsgcGridCardLayout CardLayout { get; }` | [TsgcGridCardLayout](TsgcGridCardLayout.md) |
| `TsgcGridData CurrentData { get; }` | [TsgcGridData](TsgcGridData.md) |
| `long CurrentNow { get; }` | `long` |
| `TsgcGridRasterizeEvent DetailRasterizer { get; set; }` | [TsgcGridRasterizeEvent](TsgcGridRasterizeEvent.md) |
| `bool Fading { get; }` | `bool` |
| `TsgcGridSummaryCache FooterSummaries { get; }` | [TsgcGridSummaryCache](TsgcGridSummaryCache.md) |
| `TsgcGridImageList Images { get; set; }` | [TsgcGridImageList](TsgcGridImageList.md) |
| `TsgcGridCustomDrawCellEvent OnCustomDrawCell { get; set; }` | [TsgcGridCustomDrawCellEvent](TsgcGridCustomDrawCellEvent.md) |
| `TsgcGridCellErrorEvent OnGetCellError { get; set; }` | [TsgcGridCellErrorEvent](TsgcGridCellErrorEvent.md) |
| `TsgcGridCellFontEvent OnGetCellFont { get; set; }` | [TsgcGridCellFontEvent](TsgcGridCellFontEvent.md) |
| `TsgcGridGetCellImageEvent OnGetCellImage { get; set; }` | [TsgcGridGetCellImageEvent](TsgcGridGetCellImageEvent.md) |
| `TsgcGridCellStyleEvent OnGetCellStyle { get; set; }` | [TsgcGridCellStyleEvent](TsgcGridCellStyleEvent.md) |
| `TsgcGridDetailCellFontEvent OnGetDetailCellFont { get; set; }` | [TsgcGridDetailCellFontEvent](TsgcGridDetailCellFontEvent.md) |
| `TsgcGridDetailCellStyleEvent OnGetDetailCellStyle { get; set; }` | [TsgcGridDetailCellStyleEvent](TsgcGridDetailCellStyleEvent.md) |
| `TsgcGridGetGroupTextEvent OnGetGroupText { get; set; }` | [TsgcGridGetGroupTextEvent](TsgcGridGetGroupTextEvent.md) |
| `TsgcGridGetRowIndicatorEvent OnGetRowIndicator { get; set; }` | [TsgcGridGetRowIndicatorEvent](TsgcGridGetRowIndicatorEvent.md) |
| `TsgcGridGetTagStyleEvent OnGetTagStyle { get; set; }` | [TsgcGridGetTagStyleEvent](TsgcGridGetTagStyleEvent.md) |
| `TsgcGridRenderOptions Options { get; set; }` | [TsgcGridRenderOptions](TsgcGridRenderOptions.md) |
| `bool ShowHeaderButtons { get; set; }` | `bool` |
| `int ViewportWidth { get; set; }` | `int` |

## Methods

| Method | Returns |
| --- | --- |
| `int BestFitWidth(TsgcGridData aData, TsgcGridLineView aLines, int aCol, int aSampleRows)` | `int` |
| `string CellHintText(TsgcGridData aData, int aRow, int aCol, int aWidth, bool aTruncated)` | `string` |
| `bool CellMergeRun(TsgcGridData aData, TsgcGridLineView aLines, int aLine, int aCol, out int aFirst, out int aLast)` | `bool` |
| `int CellRowHeight()` | `int` |
| `int ColumnLeft(TsgcGridColumns aColumns, TsgcGridRenderState aState, int aCol)` | `int` |
| `int ColumnRight(TsgcGridColumns aColumns, TsgcGridRenderState aState, int aCol)` | `int` |
| `int ColumnWidth(TsgcGridColumns aColumns, TsgcGridRenderState aState, int aCol)` | `int` |
| `int ContentHeight(int aRowCount)` | `int` |
| `int ContentWidth(TsgcGridColumns aColumns, TsgcGridRenderState aState)` | `int` |
| `int ContentWidth(TsgcGridColumns aColumns, TsgcGridLineView aLines, TsgcGridRenderState aState)` | `int` |
| `int EffectiveHeaderHeight()` | `int` |
| `int EffectiveRowHeight()` | `int` |
| `bool FilterRowCellBounds(TsgcGridColumns aColumns, TsgcGridLineView aLines, TsgcGridRenderState aState, int aCol, out double aLeft, out double aTop, out double aRight, out double aBottom)` | `bool` |
| `void FindBoxBounds(double aViewWidth, out double aLeft, out double aTop, out double aRight, out double aBottom)` | `void` |
| `int FrozenWidth(TsgcGridColumns aColumns, TsgcGridLineView aLines, TsgcGridRenderState aState)` | `int` |
| `void GetLineExtent(TsgcGridLineView aLines, int aIndex, double aScale, out double aTop, out double aHeight)` | `void` |
| `bool GroupChipBounds(TsgcGridLineView aLines, int aIndex, out int aLeft, out int aTop, out int aRight, out int aBottom)` | `bool` |
| `int GroupPanelDropIndex(TsgcGridLineView aLines, TsgcGridRenderState aState, double aX)` | `int` |
| `string GroupText(TsgcGridLineView aLines, int aGroup)` | `string` |
| `int GutterWidth(TsgcGridLineView aLines)` | `int` |
| `int HeaderBlockHeight()` | `int` |
| `int HeaderDropIndex(TsgcGridColumns aColumns, TsgcGridLineView aLines, TsgcGridRenderState aState, int aCol, double aX)` | `int` |
| `double HeaderDropX(TsgcGridColumns aColumns, TsgcGridLineView aLines, TsgcGridRenderState aState, int aIndex)` | `double` |
| `string HeaderHintText(TsgcGridData aData, int aCol, int aWidth)` | `string` |
| `TsgcGridHitInfo HitTest(TsgcGridData aData, TsgcGridRenderState aState, double aX, double aY)` | [TsgcGridHitInfo](TsgcGridHitInfo.md) |
| `TsgcGridHitInfo HitTest(TsgcGridData aData, TsgcGridLineView aLines, TsgcGridRenderState aState, double aX, double aY, double aHeight)` | [TsgcGridHitInfo](TsgcGridHitInfo.md) |
| `void MeasurePrintLayout(TsgcGridData aData, TsgcGridLineView aLines, TsgcGridRenderState aState, double aScale, out double aContentWidth, out double aHeaderHeight, out double aFooterHeight)` | `void` |
| `void PaintColumnDropMarker(TsgcUICanvas aCanvas, double aX, double aTop, double aBottom, double aScale)` | `void` |
| `void PaintDragChip(TsgcUICanvas aCanvas, string aCaption, double aX, double aY, double aScale)` | `void` |
| `void PrepareCards(TsgcGridData aData, int aWidth)` | `void` |
| `int PreviewHeight()` | `int` |
| `bool PreviewShown()` | `bool` |
| `void Render(TsgcGridData aData, TsgcGridRenderState aState, TsgcUICanvas aCanvas, int aWidth, int aHeight, double aScale, long aNow)` | `void` |
| `void Render(TsgcGridData aData, TsgcGridLineView aLines, TsgcGridRenderState aState, TsgcUICanvas aCanvas, int aWidth, int aHeight, double aScale, long aNow)` | `void` |
| `void SaveToSVG(TsgcGridData aData, TsgcGridRenderState aState, Stream aStream, int aWidth, int aHeight, double aScale)` | `void` |
| `void SaveToSVG(TsgcGridData aData, TsgcGridRenderState aState, string aFileName, int aWidth, int aHeight, double aScale)` | `void` |
| `void SaveToSVG(TsgcGridData aData, TsgcGridLineView aLines, TsgcGridRenderState aState, Stream aStream, int aWidth, int aHeight, double aScale)` | `void` |
| `void SaveToSVG(TsgcGridData aData, TsgcGridLineView aLines, TsgcGridRenderState aState, string aFileName, int aWidth, int aHeight, double aScale)` | `void` |
| `bool SheetTabBounds(TsgcGridRenderState aState, double aWidth, int aIndex, out double aLeft, out double aRight)` | `bool` |
| `string TagCellHint(TsgcGridData aData, int aRow, int aCol, int aWidth)` | `string` |
| `int TopAreaHeight()` | `int` |
| `bool VisibleLineRange(int aLineCount, int aHeight, double aScale, double aScrollY, out int aFirst, out int aLast)` | `bool` |
| `bool VisibleRowRange(int aRowCount, int aHeight, double aScale, double aScrollY, out int aFirst, out int aLast)` | `bool` |

