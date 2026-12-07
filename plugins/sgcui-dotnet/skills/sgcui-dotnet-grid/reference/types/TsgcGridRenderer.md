# TsgcGridRenderer

namespace: esegece.sgcGrid
assembly: esegece.sgcGrid

## Overview

The framework neutral renderer of sgcGrid, in the unit sgcGrid_Render. It paints a TsgcGridData on any sgcUICore canvas, raster or SVG, so the VCL grid, the FMX grid and the headless output look the same. Geometry is in logical pixels; Render takes the canvas size in device pixels and the scale, and snaps every edge to whole device pixels.

### TsgcGridRenderOptions

The published look of a grid: HeaderHeight, RowHeight, CellPadding (8), GridLinesH, GridLinesV, AlternateRows, SelectionMode, Theme, AccentColor, FontSize, HeaderFontSize, ShowSortGlyphs, FlashChanges, FlashDuration, FlashUpColor, FlashDownColor, FlashChangedColor, FlashMode and FormatRules, and the line view layout FrozenColumns, ShowFooter, ShowGroupPanel, GroupPanelHeight, GroupIndent and GroupSummaries. The grid controls publish the same properties. Colors returns the resolved theme colours.

The options also hold SelectionColor and SelectionTextColor (0), HeaderLines and RowLines (1), RowHeader ([]), SummaryScope (gssAll), AutoFitColumns (False), ImageCacheCount (4096) and ImageCacheMemory (64, in megabytes, 0 for no limit), which the grid controls publish with the same names and defaults; see TsgcVCLGrid. RowCellFocus (False) draws the focus frame on the focused cell of the selected row when SelectionMode is gsmRow; the grid controls set it from their RowCellNavigation property. Assign copies them all.

In the Registered edition the options also hold ViewStyle (gvsTable by default; gvsCard draws the view rows as cards) and CardOptions (TsgcGridCardOptions). In gvsCard the header, the filter row, the group panel, the footer, the frozen columns and the bands are not drawn; the find panel and the sheet tab strip stay. The rows of a server mode data that are not loaded yet draw skeleton bars in both views. See Card View.

### TsgcGridRenderState

A record with the view state of a frame: ScrollX, ScrollY, SelectedRow, SelectedCol, HotRow, HotCol, FocusRow, FocusCol, Focused, FocusLine, HotLine and ColWidths. sgcGridRenderState returns an empty state with nothing selected. FocusLine and HotLine are display lines, -1 by default; FocusLine -1 focuses the line of FocusRow.

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `TsgcGridBands Bands { get; set; }` | [TsgcGridBands](TsgcGridBands.md) | The band headers to paint, nil for none. Not owned; the grids set it. All editions. |
| `TsgcGridCardLayout CardLayout { get; }` | [TsgcGridCardLayout](TsgcGridCardLayout.md) | The card geometry of the last card frame or PrepareCards. Registered edition only. |
| `TsgcGridData CurrentData { get; }` | [TsgcGridData](TsgcGridData.md) | The data and the tick of the frame being painted, valid in OnGetCellStyle. |
| `long CurrentNow { get; }` | `long` | The data and the tick of the frame being painted, valid in OnGetCellStyle. |
| `TsgcGridRasterizeEvent DetailRasterizer { get; set; }` | [TsgcGridRasterizeEvent](TsgcGridRasterizeEvent.md) | |
| `bool Fading { get; }` | `bool` | True after a frame that painted a flash still in progress. |
| `TsgcGridSummaryCache FooterSummaries { get; }` | [TsgcGridSummaryCache](TsgcGridSummaryCache.md) | The footer values, refreshed by every frame with ShowFooter. |
| `TsgcGridImageList Images { get; set; }` | [TsgcGridImageList](TsgcGridImageList.md) | The images of the image cells, nil for none. Not owned; the grids set it. All editions. |
| `TsgcGridCustomDrawCellEvent OnCustomDrawCell { get; set; }` | [TsgcGridCustomDrawCellEvent](TsgcGridCustomDrawCellEvent.md) | Raised for every painted data cell after its background and before its content, with the data lock held; Sender is EventSender, the grid when the renderer paints a TsgcVCLGrid or a TsgcFMXGrid. aCanvas is clipped to the cell aLeft, aTop, aRight, aBottom (canvas coordinates), aState is a TsgcGridCellDrawStates set (gdsSelected, gdsHot), and aDefaultDraw False skips the default content. Not raised for the header, the footer, the group rows and the filter row. Printing, PDF, SVG and PNG output raise it too. All editions. See Cell Types. |
| `TsgcGridCellErrorEvent OnGetCellError { get; set; }` | [TsgcGridCellErrorEvent](TsgcGridCellErrorEvent.md) | |
| `TsgcGridCellFontEvent OnGetCellFont { get; set; }` | [TsgcGridCellFontEvent](TsgcGridCellFontEvent.md) | The font styles and the size in DIPs of a data cell, raised after OnGetCellStyle when assigned; aSize 0 or less keeps the size. Print forwards it. All editions. |
| `TsgcGridGetCellImageEvent OnGetCellImage { get; set; }` | [TsgcGridGetCellImageEvent](TsgcGridGetCellImageEvent.md) | The image of a gcdImage cell whose value is not an image index, raised on a cache miss with an empty aImage. Sender is the renderer, the print renderer when printing, and ImageRequestWidth and ImageRequestHeight hold the drawn size. The image is resampled once to that size and cached. Print forwards it. All editions. |
| `TsgcGridCellStyleEvent OnGetCellStyle { get; set; }` | [TsgcGridCellStyleEvent](TsgcGridCellStyleEvent.md) | Raised last for every painted cell with the data lock held; Sender is EventSender, the grid when the renderer paints a TsgcVCLGrid or a TsgcFMXGrid. Read the grid cells, never the DataSet, in this event and in every render event. |
| `TsgcGridDetailCellFontEvent OnGetDetailCellFont { get; set; }` | [TsgcGridDetailCellFontEvent](TsgcGridDetailCellFontEvent.md) | |
| `TsgcGridDetailCellStyleEvent OnGetDetailCellStyle { get; set; }` | [TsgcGridDetailCellStyleEvent](TsgcGridDetailCellStyleEvent.md) | |
| `TsgcGridGetGroupTextEvent OnGetGroupText { get; set; }` | [TsgcGridGetGroupTextEvent](TsgcGridGetGroupTextEvent.md) | Changes the caption of a group row. Raised with the data lock held. |
| `TsgcGridGetRowIndicatorEvent OnGetRowIndicator { get; set; }` | [TsgcGridGetRowIndicatorEvent](TsgcGridGetRowIndicatorEvent.md) | The glyph of the row indicator of every painted data row, with RowHeader grhIndicator. All editions. |
| `TsgcGridGetTagStyleEvent OnGetTagStyle { get; set; }` | [TsgcGridGetTagStyleEvent](TsgcGridGetTagStyleEvent.md) | Raised for every tag of a painted gcdTags cell with the data lock held; Sender is EventSender, the grid when the renderer paints a TsgcVCLGrid or a TsgcFMXGrid. aIndex is the position of the tag aTag in the cell, aBack and aFore arrive with the TagColors or automatic colours, and aVisible False hides the tag. All editions. See Cell Types. |
| `TsgcGridRenderOptions Options { get; set; }` | [TsgcGridRenderOptions](TsgcGridRenderOptions.md) | The look. |
| `bool ShowHeaderButtons { get; set; }` | `bool` | False hides the header button of every column; the print copy sets it. True by default. Public. |
| `int ViewportWidth { get; set; }` | `int` | The client width in DIPs without the vertical scroll bar, which AutoFitColumns shares among the columns; 0 (default) fits nothing. The grids set it. Public. |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `int BestFitWidth(TsgcGridData aData, TsgcGridLineView aLines, int aCol, int aSampleRows)` | `int` | The width in DIPs that fits the header and up to aSampleRows cells of a column, without changing it. All editions. See Best Fit. |
| `string CellHintText(TsgcGridData aData, int aRow, int aCol, int aWidth, bool aTruncated)` | `string` | The hint of a data cell: the tag hint when there is one, else with aTruncated the full text when it does not fit aWidth in DIPs (styled font and wrapped lines included), else empty. All editions. |
| `bool CellMergeRun(TsgcGridData aData, TsgcGridLineView aLines, int aLine, int aCol, out int aFirst, out int aLast)` | `bool` | |
| `int CellRowHeight()` | `int` | |
| `int ColumnLeft(TsgcGridColumns aColumns, TsgcGridRenderState aState, int aCol)` | `int` | Geometry helpers. |
| `int ColumnRight(TsgcGridColumns aColumns, TsgcGridRenderState aState, int aCol)` | `int` | Geometry helpers. |
| `int ColumnWidth(TsgcGridColumns aColumns, TsgcGridRenderState aState, int aCol)` | `int` | Geometry helpers. |
| `int ContentHeight(int aRowCount)` | `int` | Geometry helpers. |
| `int ContentWidth(TsgcGridColumns aColumns, TsgcGridRenderState aState)` | `int` | Geometry helpers. |
| `int ContentWidth(TsgcGridColumns aColumns, TsgcGridLineView aLines, TsgcGridRenderState aState)` | `int` | Geometry helpers. |
| `int EffectiveHeaderHeight()` | `int` | The row and header heights after RowLines and HeaderLines; exactly RowHeight and HeaderHeight when both are 1. Every geometry of the grids uses them. All editions. |
| `int EffectiveRowHeight()` | `int` | The row and header heights after RowLines and HeaderLines; exactly RowHeight and HeaderHeight when both are 1. Every geometry of the grids uses them. All editions. |
| `bool FilterRowCellBounds(TsgcGridColumns aColumns, TsgcGridLineView aLines, TsgcGridRenderState aState, int aCol, out double aLeft, out double aTop, out double aRight, out double aBottom)` | `bool` | The editable part of the filter row cell of a column. False without filter row, or for a hidden, image or sparkline column. All editions. |
| `void FindBoxBounds(double aViewWidth, out double aLeft, out double aTop, out double aRight, out double aBottom)` | `void` | The text box of the find panel, relative to the viewport. All editions. |
| `int FrozenWidth(TsgcGridColumns aColumns, TsgcGridLineView aLines, TsgcGridRenderState aState)` | `int` | Line view geometry: the visible lines without the group panel and the footer, the width of the group chevrons, the width that does not scroll and the full width. |
| `void GetLineExtent(TsgcGridLineView aLines, int aIndex, double aScale, out double aTop, out double aHeight)` | `void` | |
| `bool GroupChipBounds(TsgcGridLineView aLines, int aIndex, out int aLeft, out int aTop, out int aRight, out int aBottom)` | `bool` | The drop slot on the group panel, the bounds of a chip, and the painting of the dragged chip, for hosts that drag headers to the group panel. |
| `int GroupPanelDropIndex(TsgcGridLineView aLines, TsgcGridRenderState aState, double aX)` | `int` | The drop slot on the group panel, the bounds of a chip, and the painting of the dragged chip, for hosts that drag headers to the group panel. |
| `string GroupText(TsgcGridLineView aLines, int aGroup)` | `string` | The caption of a group row, OnGetGroupText applied. |
| `int GutterWidth(TsgcGridLineView aLines)` | `int` | Line view geometry: the visible lines without the group panel and the footer, the width of the group chevrons, the width that does not scroll and the full width. |
| `int HeaderBlockHeight()` | `int` | Height in DIPs of the band rows, the column header and the filter row. All editions. |
| `int HeaderDropIndex(TsgcGridColumns aColumns, TsgcGridLineView aLines, TsgcGridRenderState aState, int aCol, double aX)` | `int` | The drop slot of a dragged column at aX, limited to its frozen side and band; -1 for a hidden or unknown column. All editions. |
| `double HeaderDropX(TsgcGridColumns aColumns, TsgcGridLineView aLines, TsgcGridRenderState aState, int aIndex)` | `double` | The x position in DIPs of a drop slot, -1 when invalid. All editions. |
| `string HeaderHintText(TsgcGridData aData, int aCol, int aWidth)` | `string` | The caption of a column when it does not fit aWidth (HeaderLines aware), else empty. All editions. |
| `TsgcGridHitInfo HitTest(TsgcGridData aData, TsgcGridRenderState aState, double aX, double aY)` | [TsgcGridHitInfo](TsgcGridHitInfo.md) | The part (ghpNone, ghpHeader, ghpHeaderResize, ghpCell), row and column under a point. ghpLink is the drawn text of a gcdLink cell, ghpRowHeader, ghpRowCheck and ghpHeaderCheck are parts of the row header strip and ghpHeaderButton is the button of a HeaderButton column. |
| `TsgcGridHitInfo HitTest(TsgcGridData aData, TsgcGridLineView aLines, TsgcGridRenderState aState, double aX, double aY, double aHeight)` | [TsgcGridHitInfo](TsgcGridHitInfo.md) | The part (ghpNone, ghpHeader, ghpHeaderResize, ghpCell), row and column under a point. ghpLink is the drawn text of a gcdLink cell, ghpRowHeader, ghpRowCheck and ghpHeaderCheck are parts of the row header strip and ghpHeaderButton is the button of a HeaderButton column. |
| `void MeasurePrintLayout(TsgcGridData aData, TsgcGridLineView aLines, TsgcGridRenderState aState, double aScale, out double aContentWidth, out double aHeaderHeight, out double aFooterHeight)` | `void` | |
| `void PaintColumnDropMarker(TsgcUICanvas aCanvas, double aX, double aTop, double aBottom, double aScale)` | `void` | Paints the column drop marker. All editions. |
| `void PaintDragChip(TsgcUICanvas aCanvas, string aCaption, double aX, double aY, double aScale)` | `void` | The drop slot on the group panel, the bounds of a chip, and the painting of the dragged chip, for hosts that drag headers to the group panel. |
| `void PrepareCards(TsgcGridData aData, int aWidth)` | `void` | Prepares CardLayout for a viewport aWidth DIPs wide and the view rows of aData, for hosts and print. Every card frame prepares it too. Registered edition only. |
| `int PreviewHeight()` | `int` | |
| `bool PreviewShown()` | `bool` | |
| `void Render(TsgcGridData aData, TsgcGridRenderState aState, TsgcUICanvas aCanvas, int aWidth, int aHeight, double aScale, long aNow)` | `void` | Paints a frame. |
| `void Render(TsgcGridData aData, TsgcGridLineView aLines, TsgcGridRenderState aState, TsgcUICanvas aCanvas, int aWidth, int aHeight, double aScale, long aNow)` | `void` | Paints a frame. |
| `void SaveToSVG(TsgcGridData aData, TsgcGridRenderState aState, Stream aStream, int aWidth, int aHeight, double aScale)` | `void` | Write a frame to a stream or a file, with an optional scale. |
| `void SaveToSVG(TsgcGridData aData, TsgcGridRenderState aState, string aFileName, int aWidth, int aHeight, double aScale)` | `void` | Write a frame to a stream or a file, with an optional scale. |
| `void SaveToSVG(TsgcGridData aData, TsgcGridLineView aLines, TsgcGridRenderState aState, Stream aStream, int aWidth, int aHeight, double aScale)` | `void` | Write a frame to a stream or a file, with an optional scale. |
| `void SaveToSVG(TsgcGridData aData, TsgcGridLineView aLines, TsgcGridRenderState aState, string aFileName, int aWidth, int aHeight, double aScale)` | `void` | Write a frame to a stream or a file, with an optional scale. |
| `bool SheetTabBounds(TsgcGridRenderState aState, double aWidth, int aIndex, out double aLeft, out double aRight)` | `bool` | |
| `string TagCellHint(TsgcGridData aData, int aRow, int aCol, int aWidth)` | `string` | The visible tags of a gcdTags cell joined by ', ' when the cell, at the width aWidth in DIPs, does not draw all of them; empty when every tag fits and for the other columns. The grids show it as the hint. All editions. See Cell Types. |
| `int TopAreaHeight()` | `int` | Height in DIPs of the find panel and the group panel above the header block. All editions. |
| `bool VisibleLineRange(int aLineCount, int aHeight, double aScale, double aScrollY, out int aFirst, out int aLast)` | `bool` | Line view geometry: the visible lines without the group panel and the footer, the width of the group chevrons, the width that does not scroll and the full width. |
| `bool VisibleRowRange(int aRowCount, int aHeight, double aScale, double aScrollY, out int aFirst, out int aLast)` | `bool` | Geometry helpers. |

