# TsgcGridRenderer

kind: class
unit: sgcGrid_Render

## Overview

The framework neutral renderer of sgcGrid, in the unit sgcGrid_Render. It paints a TsgcGridData on any sgcUICore canvas, raster or SVG, so the VCL grid, the FMX grid and the headless output look the same. Geometry is in logical pixels; Render takes the canvas size in device pixels and the scale, and snaps every edge to whole device pixels.

### TsgcGridRenderOptions

The published look of a grid: HeaderHeight, RowHeight, CellPadding (8), GridLinesH, GridLinesV, AlternateRows, SelectionMode, Theme, AccentColor, FontSize, HeaderFontSize, ShowSortGlyphs, FlashChanges, FlashDuration, FlashUpColor, FlashDownColor, FlashChangedColor, FlashMode and FormatRules, and the line view layout FrozenColumns, ShowFooter, ShowGroupPanel, GroupPanelHeight, GroupIndent and GroupSummaries. The grid controls publish the same properties. Colors returns the resolved theme colours.

The options also hold SelectionColor and SelectionTextColor (0), HeaderLines and RowLines (1), RowHeader ([]), SummaryScope (gssAll), AutoFitColumns (False), ImageCacheCount (4096) and ImageCacheMemory (64, in megabytes, 0 for no limit), which the grid controls publish with the same names and defaults; see TsgcVCLGrid. RowCellFocus (False) draws the focus frame on the focused cell of the selected row when SelectionMode is gsmRow; the grid controls set it from their RowCellNavigation property. Assign copies them all.

In the Registered edition the options also hold ViewStyle (gvsTable by default; gvsCard draws the view rows as cards) and CardOptions (TsgcGridCardOptions). In gvsCard the header, the filter row, the group panel, the footer, the frozen columns and the bands are not drawn; the find panel and the sheet tab strip stay. The rows of a server mode data that are not loaded yet draw skeleton bars in both views. See Card View.

### TsgcGridRenderState

A record with the view state of a frame: ScrollX, ScrollY, SelectedRow, SelectedCol, HotRow, HotCol, FocusRow, FocusCol, Focused, FocusLine, HotLine and ColWidths. sgcGridRenderState returns an empty state with nothing selected. FocusLine and HotLine are display lines, -1 by default; FocusLine -1 focuses the line of FocusRow.

### Example

```pascal
uses
  SysUtils,
  sgcUICore_Theme, sgcGrid_Columns, sgcGrid_Data, sgcGrid_Format,
  sgcGrid_Render;

var
  oData: TsgcGridData;
  oOptions: TsgcGridRenderOptions;
  vState: TsgcGridRenderState;
begin
  // nil: the data creates and owns its own columns
  oData := TsgcGridData.Create(nil);
  oOptions := TsgcGridRenderOptions.Create;
  try
    // '.' decimals and ',' thousands whatever the locale
    oData.UseInvariantFormat;
    oData.Columns.Add('Symbol', 'Symbol');
    oData.Columns.Add('Price', 'Price', gdtFloat).DisplayFormat := '#,##0.00';
    oData.Columns.Add('Change', 'Change %', gdtFloat).DisplayFormat :=
      '+0.00;-0.00;0.00';
    oData.Columns.Add('Volume', 'Volume', gdtInteger).DisplayFormat := '#,##0';
    oData.Columns.Add('Halted', 'Halted', gdtBoolean).Width := 70;
    oData.AppendRow('MSFT', ['MSFT', 412.5, 1.25, 1200500, False]);
    oData.AppendRow('AAPL', ['AAPL', 228.1, -0.84, 3400200, False]);
    oData.AppendRow('GOOG', ['GOOG', 171.9, 0.37, 980100, False]);
    oData.AppendRow('AMZN', ['AMZN', 186.4, -2.10, 2250000, True]);
    oData.AppendRow('NVDA', ['NVDA', 121.7, 3.02, 5120750, False]);
    oData.Columns[1].SortOrder := gsoDescending;

    oOptions.Theme := utDark;
    oOptions.FormatRules.Add('Change', gfoLess, '0', 0,
      sgcUIARGB($FF, $F0, $60, $60));
    oOptions.FormatRules.Add('Volume', gfoGreater, '5000000', 0, 0, True);

    vState := sgcGridRenderState;
    vState.SelectedRow := 1;
    // 470 x 200 logical pixels, written at scale 2 as 940 x 400 pixels
    sgcGridSaveToPNG(oData, oOptions, vState, 'grid.png', 470, 200, 2);
    sgcGridSaveToSVG(oData, oOptions, vState, 'grid.svg', 470, 200);
  finally
    oOptions.Free;
    oData.Free;
  end;
end;
```

## Properties

| Delphi | Type | Description |
| --- | --- | --- |
| `CardLayout: TsgcGridCardLayout (read-only)` | [TsgcGridCardLayout](./TsgcGridCardLayout.md) | The card geometry of the last card frame or PrepareCards. Registered edition only. |
| `SwipeActions: TsgcGridCardSwipeActions` | [TsgcGridCardSwipeActions](./TsgcGridCardSwipeActions.md) |  |
| `Bands: TsgcGridBands` | [TsgcGridBands](./TsgcGridBands.md) | The band headers to paint, nil for none. Not owned; the grids set it. All editions. |
| `Images: TsgcGridImageList` | [TsgcGridImageList](./TsgcGridImageList.md) | The images of the image cells, nil for none. Not owned; the grids set it. All editions. |
| `Options: TsgcGridRenderOptions` | [TsgcGridRenderOptions](./TsgcGridRenderOptions.md) | The look. |
| `CurrentData: TsgcGridData (read-only)` | [TsgcGridData](./TsgcGridData.md) | The data and the tick of the frame being painted, valid in OnGetCellStyle. |
| `CurrentNow: Int64 (read-only)` | `Int64` | The data and the tick of the frame being painted, valid in OnGetCellStyle. |
| `Fading: Boolean (read-only)` | `Boolean` | True after a frame that painted a flash still in progress. |
| `ShowHeaderButtons: Boolean` | `Boolean` | False hides the header button of every column; the print copy sets it. True by default. Public. |
| `FooterSummaries: TsgcGridSummaryCache (read-only)` | [TsgcGridSummaryCache](./TsgcGridSummaryCache.md) | The footer values, refreshed by every frame with ShowFooter. |
| `ViewportWidth: Integer` | `Integer` | The client width in DIPs without the vertical scroll bar, which AutoFitColumns shares among the columns; 0 (default) fits nothing. The grids set it. Public. |

## Events

| Delphi | Type | Description |
| --- | --- | --- |
| `OnGetCellStyle: TsgcGridCellStyleEvent` | [TsgcGridCellStyleEvent](./TsgcGridCellStyleEvent.md) | Raised last for every painted cell with the data lock held; Sender is EventSender, the grid when the renderer paints a TsgcVCLGrid or a TsgcFMXGrid. Read the grid cells, never the DataSet, in this event and in every render event. |
| `OnGetCellFont: TsgcGridCellFontEvent` | [TsgcGridCellFontEvent](./TsgcGridCellFontEvent.md) | The font styles and the size in DIPs of a data cell, raised after OnGetCellStyle when assigned; aSize 0 or less keeps the size. Print forwards it. All editions. |
| `OnGetCellError: TsgcGridCellErrorEvent` | [TsgcGridCellErrorEvent](./TsgcGridCellErrorEvent.md) |  |
| `OnGetDetailCellStyle: TsgcGridDetailCellStyleEvent` | [TsgcGridDetailCellStyleEvent](./TsgcGridDetailCellStyleEvent.md) |  |
| `OnGetDetailCellFont: TsgcGridDetailCellFontEvent` | [TsgcGridDetailCellFontEvent](./TsgcGridDetailCellFontEvent.md) |  |
| `OnGetCardStyle: TsgcGridCardStyleEvent` | [TsgcGridCardStyleEvent](./TsgcGridCardStyleEvent.md) |  |
| `OnGetCardItem: TsgcGridGetCardItemEvent` | [TsgcGridGetCardItemEvent](./TsgcGridGetCardItemEvent.md) |  |
| `OnGetCellImage: TsgcGridGetCellImageEvent` | [TsgcGridGetCellImageEvent](./TsgcGridGetCellImageEvent.md) | The image of a gcdImage cell whose value is not an image index, raised on a cache miss with an empty aImage. Sender is the renderer, the print renderer when printing, and ImageRequestWidth and ImageRequestHeight hold the drawn size. The image is resampled once to that size and cached. Print forwards it. All editions. |
| `OnGetRowIndicator: TsgcGridGetRowIndicatorEvent` | [TsgcGridGetRowIndicatorEvent](./TsgcGridGetRowIndicatorEvent.md) | The glyph of the row indicator of every painted data row, with RowHeader grhIndicator. All editions. |
| `OnGetTagStyle: TsgcGridGetTagStyleEvent` | [TsgcGridGetTagStyleEvent](./TsgcGridGetTagStyleEvent.md) | Raised for every tag of a painted gcdTags cell with the data lock held; Sender is EventSender, the grid when the renderer paints a TsgcVCLGrid or a TsgcFMXGrid. aIndex is the position of the tag aTag in the cell, aBack and aFore arrive with the TagColors or automatic colours, and aVisible False hides the tag. All editions. See Cell Types. |
| `OnCustomDrawCell: TsgcGridCustomDrawCellEvent` | [TsgcGridCustomDrawCellEvent](./TsgcGridCustomDrawCellEvent.md) | Raised for every painted data cell after its background and before its content, with the data lock held; Sender is EventSender, the grid when the renderer paints a TsgcVCLGrid or a TsgcFMXGrid. aCanvas is clipped to the cell aLeft, aTop, aRight, aBottom (canvas coordinates), aState is a TsgcGridCellDrawStates set (gdsSelected, gdsHot), and aDefaultDraw False skips the default content. Not raised for the header, the footer, the group rows and the filter row. Printing, PDF, SVG and PNG output raise it too. All editions. See Cell Types. |
| `OnGetGroupText: TsgcGridGetGroupTextEvent` | [TsgcGridGetGroupTextEvent](./TsgcGridGetGroupTextEvent.md) | Changes the caption of a group row. Raised with the data lock held. |

## Methods

```pascal
function ColumnWidth(aColumns: TsgcGridColumns; const aState: TsgcGridRenderState; aCol: Integer): Integer;
function ColumnLeft(aColumns: TsgcGridColumns; const aState: TsgcGridRenderState; aCol: Integer): Integer;
function ColumnRight(aColumns: TsgcGridColumns; const aState: TsgcGridRenderState; aCol: Integer): Integer;
function ContentWidth(aColumns: TsgcGridColumns; const aState: TsgcGridRenderState): Integer;
function ContentHeight(aRowCount: Integer): Integer;
function VisibleRowRange(aRowCount, aHeight: Integer; aScale, aScrollY: Double; out aFirst, aLast: Integer): Boolean;
function HitTest(aData: TsgcGridData; const aState: TsgcGridRenderState; aX, aY: Double): TsgcGridHitInfo;
procedure Render(aData: TsgcGridData; const aState: TsgcGridRenderState; aCanvas: TsgcUICanvas; aWidth, aHeight: Integer; aScale: Double; aNow: Int64);
procedure SaveToPNG(aData: TsgcGridData; const aState: TsgcGridRenderState; aStream: TStream; aWidth, aHeight: Integer; aScale: Double = 1);
procedure SaveToPNG(aData: TsgcGridData; const aState: TsgcGridRenderState; const aFileName: string; aWidth, aHeight: Integer; aScale: Double = 1);
procedure SaveToSVG(aData: TsgcGridData; const aState: TsgcGridRenderState; aStream: TStream; aWidth, aHeight: Integer; aScale: Double = 1);
procedure SaveToSVG(aData: TsgcGridData; const aState: TsgcGridRenderState; const aFileName: string; aWidth, aHeight: Integer; aScale: Double = 1);
procedure Render(aData: TsgcGridData; aLines: TsgcGridLineView; const aState: TsgcGridRenderState; aCanvas: TsgcUICanvas; aWidth, aHeight: Integer; aScale: Double; aNow: Int64);
function HitTest(aData: TsgcGridData; aLines: TsgcGridLineView; const aState: TsgcGridRenderState; aX, aY: Double; aHeight: Double = 0): TsgcGridHitInfo;
procedure SaveToPNG(aData: TsgcGridData; aLines: TsgcGridLineView; const aState: TsgcGridRenderState; aStream: TStream; aWidth, aHeight: Integer; aScale: Double = 1);
procedure SaveToPNG(aData: TsgcGridData; aLines: TsgcGridLineView; const aState: TsgcGridRenderState; const aFileName: string; aWidth, aHeight: Integer; aScale: Double = 1);
procedure SaveToSVG(aData: TsgcGridData; aLines: TsgcGridLineView; const aState: TsgcGridRenderState; aStream: TStream; aWidth, aHeight: Integer; aScale: Double = 1);
procedure SaveToSVG(aData: TsgcGridData; aLines: TsgcGridLineView; const aState: TsgcGridRenderState; const aFileName: string; aWidth, aHeight: Integer; aScale: Double = 1);
function VisibleLineRange(aLineCount, aHeight: Integer; aScale, aScrollY: Double; out aFirst, aLast: Integer): Boolean;
function GutterWidth(aLines: TsgcGridLineView): Integer;
function FrozenWidth(aColumns: TsgcGridColumns; aLines: TsgcGridLineView; const aState: TsgcGridRenderState): Integer;
function ContentWidth(aColumns: TsgcGridColumns; aLines: TsgcGridLineView; const aState: TsgcGridRenderState): Integer;
function GroupPanelDropIndex(aLines: TsgcGridLineView; const aState: TsgcGridRenderState; aX: Double): Integer;
procedure PaintDragChip(aCanvas: TsgcUICanvas; const aCaption: string; aX, aY, aScale: Double);
function GroupText(aLines: TsgcGridLineView; aGroup: Integer): string;
function GroupChipBounds(aLines: TsgcGridLineView; aIndex: Integer; out aLeft, aTop, aRight, aBottom: Integer): Boolean;
function SheetTabBounds(const aState: TsgcGridRenderState; aWidth: Double; aIndex: Integer; out aLeft, aRight: Double): Boolean;
procedure PrepareCards(aData: TsgcGridData; aWidth: Integer);
procedure PrepareCards(aData: TsgcGridData; aLines: TsgcGridLineView; aWidth: Integer);
function HeaderBlockHeight: Integer;
function EffectiveRowHeight: Integer;
function CellRowHeight: Integer;
function PreviewShown: Boolean;
function PreviewHeight: Integer;
function CellMergeRun(aData: TsgcGridData; aLines: TsgcGridLineView; aLine, aCol: Integer; out aFirst, aLast: Integer): Boolean;
function EffectiveHeaderHeight: Integer;
function TopAreaHeight: Integer;
procedure FindBoxBounds(aViewWidth: Double; out aLeft, aTop, aRight, aBottom: Double);
function FilterRowCellBounds(aColumns: TsgcGridColumns; aLines: TsgcGridLineView; const aState: TsgcGridRenderState; aCol: Integer; out aLeft, aTop, aRight, aBottom: Double): Boolean;
function HeaderDropIndex(aColumns: TsgcGridColumns; aLines: TsgcGridLineView; const aState: TsgcGridRenderState; aCol: Integer; aX: Double): Integer;
function HeaderDropX(aColumns: TsgcGridColumns; aLines: TsgcGridLineView; const aState: TsgcGridRenderState; aIndex: Integer): Double;
procedure PaintColumnDropMarker(aCanvas: TsgcUICanvas; aX, aTop, aBottom, aScale: Double);
function BestFitWidth(aData: TsgcGridData; aLines: TsgcGridLineView; aCol: Integer; aSampleRows: Integer = 1000): Integer;
function TagCellHint(aData: TsgcGridData; aRow, aCol, aWidth: Integer): string;
function CellHintText(aData: TsgcGridData; aRow, aCol, aWidth: Integer; aTruncated: Boolean): string;
function HeaderHintText(aData: TsgcGridData; aCol, aWidth: Integer): string;
procedure MeasurePrintLayout(aData: TsgcGridData; aLines: TsgcGridLineView; const aState: TsgcGridRenderState; aScale: Double; out aContentWidth, aHeaderHeight, aFooterHeight: Double);
procedure GetLineExtent(aLines: TsgcGridLineView; aIndex: Integer; aScale: Double; out aTop, aHeight: Double);
```

| Methods | Description |
| --- | --- |
| `ColumnWidth` | Geometry helpers. |
| `ColumnLeft` | Geometry helpers. |
| `ColumnRight` | Geometry helpers. |
| `ContentWidth` | Geometry helpers. |
| `ContentHeight` | Geometry helpers. |
| `VisibleRowRange` | Geometry helpers. |
| `HitTest` | The part (ghpNone, ghpHeader, ghpHeaderResize, ghpCell), row and column under a point. ghpLink is the drawn text of a gcdLink cell, ghpRowHeader, ghpRowCheck and ghpHeaderCheck are parts of the row header strip and ghpHeaderButton is the button of a HeaderButton column. |
| `Render` | Paints a frame. |
| `SaveToPNG` | Write a frame of display lines to a stream or a file. |
| `SaveToSVG` | Write a frame to a stream or a file, with an optional scale. |
| `VisibleLineRange` | Line view geometry: the visible lines without the group panel and the footer, the width of the group chevrons, the width that does not scroll and the full width. |
| `GutterWidth` | Line view geometry: the visible lines without the group panel and the footer, the width of the group chevrons, the width that does not scroll and the full width. |
| `FrozenWidth` | Line view geometry: the visible lines without the group panel and the footer, the width of the group chevrons, the width that does not scroll and the full width. |
| `GroupPanelDropIndex` | The drop slot on the group panel, the bounds of a chip, and the painting of the dragged chip, for hosts that drag headers to the group panel. |
| `PaintDragChip` | The drop slot on the group panel, the bounds of a chip, and the painting of the dragged chip, for hosts that drag headers to the group panel. |
| `GroupText` | The caption of a group row, OnGetGroupText applied. |
| `GroupChipBounds` | The drop slot on the group panel, the bounds of a chip, and the painting of the dragged chip, for hosts that drag headers to the group panel. |
| `PrepareCards` | Prepares CardLayout for a viewport aWidth DIPs wide and the view rows of aData, for hosts and print. Every card frame prepares it too. Registered edition only. |
| `HeaderBlockHeight` | Height in DIPs of the band rows, the column header and the filter row. All editions. |
| `EffectiveRowHeight` | The row and header heights after RowLines and HeaderLines; exactly RowHeight and HeaderHeight when both are 1. Every geometry of the grids uses them. All editions. |
| `EffectiveHeaderHeight` | The row and header heights after RowLines and HeaderLines; exactly RowHeight and HeaderHeight when both are 1. Every geometry of the grids uses them. All editions. |
| `TopAreaHeight` | Height in DIPs of the find panel and the group panel above the header block. All editions. |
| `FindBoxBounds` | The text box of the find panel, relative to the viewport. All editions. |
| `FilterRowCellBounds` | The editable part of the filter row cell of a column. False without filter row, or for a hidden, image or sparkline column. All editions. |
| `HeaderDropIndex` | The drop slot of a dragged column at aX, limited to its frozen side and band; -1 for a hidden or unknown column. All editions. |
| `HeaderDropX` | The x position in DIPs of a drop slot, -1 when invalid. All editions. |
| `PaintColumnDropMarker` | Paints the column drop marker. All editions. |
| `BestFitWidth` | The width in DIPs that fits the header and up to aSampleRows cells of a column, without changing it. All editions. See Best Fit. |
| `TagCellHint` | The visible tags of a gcdTags cell joined by ', ' when the cell, at the width aWidth in DIPs, does not draw all of them; empty when every tag fits and for the other columns. The grids show it as the hint. All editions. See Cell Types. |
| `CellHintText` | The hint of a data cell: the tag hint when there is one, else with aTruncated the full text when it does not fit aWidth in DIPs (styled font and wrapped lines included), else empty. All editions. |
| `HeaderHintText` | The caption of a column when it does not fit aWidth (HeaderLines aware), else empty. All editions. |

## Method details

### ColumnWidth

Geometry helpers.

```pascal
function ColumnWidth(aColumns: TsgcGridColumns; const aState: TsgcGridRenderState; aCol: Integer): Integer;
```

```cpp
int __fastcall ColumnWidth(TsgcGridColumns * aColumns, const TsgcGridRenderState &aState, int aCol);
```

### ColumnLeft

Geometry helpers.

```pascal
function ColumnLeft(aColumns: TsgcGridColumns; const aState: TsgcGridRenderState; aCol: Integer): Integer;
```

```cpp
int __fastcall ColumnLeft(TsgcGridColumns * aColumns, const TsgcGridRenderState &aState, int aCol);
```

### ColumnRight

Geometry helpers.

```pascal
function ColumnRight(aColumns: TsgcGridColumns; const aState: TsgcGridRenderState; aCol: Integer): Integer;
```

```cpp
int __fastcall ColumnRight(TsgcGridColumns * aColumns, const TsgcGridRenderState &aState, int aCol);
```

### ContentWidth

Geometry helpers.

```pascal
function ContentWidth(aColumns: TsgcGridColumns; const aState: TsgcGridRenderState): Integer;
function ContentWidth(aColumns: TsgcGridColumns; aLines: TsgcGridLineView; const aState: TsgcGridRenderState): Integer;
```

```cpp
int __fastcall ContentWidth(TsgcGridColumns * aColumns, const TsgcGridRenderState &aState);
int __fastcall ContentWidth(TsgcGridColumns * aColumns, TsgcGridLineView * aLines, const TsgcGridRenderState &aState);
```

### ContentHeight

Geometry helpers.

```pascal
function ContentHeight(aRowCount: Integer): Integer;
```

```cpp
int __fastcall ContentHeight(int aRowCount);
```

### VisibleRowRange

Geometry helpers.

```pascal
function VisibleRowRange(aRowCount, aHeight: Integer; aScale, aScrollY: Double; out aFirst, aLast: Integer): Boolean;
```

```cpp
bool __fastcall VisibleRowRange(int aRowCount, int aHeight, double aScale, double aScrollY, int &aFirst, int &aLast);
```

### HitTest

The part (ghpNone, ghpHeader, ghpHeaderResize, ghpCell), row and column under a point. ghpLink is the drawn text of a gcdLink cell, ghpRowHeader, ghpRowCheck and ghpHeaderCheck are parts of the row header strip and ghpHeaderButton is the button of a HeaderButton column.

```pascal
function HitTest(aData: TsgcGridData; const aState: TsgcGridRenderState; aX, aY: Double): TsgcGridHitInfo;
function HitTest(aData: TsgcGridData; aLines: TsgcGridLineView; const aState: TsgcGridRenderState; aX, aY: Double; aHeight: Double = 0): TsgcGridHitInfo;
```

```cpp
TsgcGridHitInfo __fastcall HitTest(TsgcGridData * aData, const TsgcGridRenderState &aState, double aX, double aY);
TsgcGridHitInfo __fastcall HitTest(TsgcGridData * aData, TsgcGridLineView * aLines, const TsgcGridRenderState &aState, double aX, double aY, double aHeight = 0);
```

**Returns:** TsgcGridHitInfo

### Render

Paints a frame.

```pascal
procedure Render(aData: TsgcGridData; const aState: TsgcGridRenderState; aCanvas: TsgcUICanvas; aWidth, aHeight: Integer; aScale: Double; aNow: Int64);
procedure Render(aData: TsgcGridData; aLines: TsgcGridLineView; const aState: TsgcGridRenderState; aCanvas: TsgcUICanvas; aWidth, aHeight: Integer; aScale: Double; aNow: Int64);
```

```cpp
void __fastcall Render(TsgcGridData * aData, const TsgcGridRenderState &aState, TsgcUICanvas * aCanvas, int aWidth, int aHeight, double aScale, long long aNow);
void __fastcall Render(TsgcGridData * aData, TsgcGridLineView * aLines, const TsgcGridRenderState &aState, TsgcUICanvas * aCanvas, int aWidth, int aHeight, double aScale, long long aNow);
```

### SaveToPNG

Write a frame of display lines to a stream or a file.

```pascal
procedure SaveToPNG(aData: TsgcGridData; const aState: TsgcGridRenderState; aStream: TStream; aWidth, aHeight: Integer; aScale: Double = 1);
procedure SaveToPNG(aData: TsgcGridData; const aState: TsgcGridRenderState; const aFileName: string; aWidth, aHeight: Integer; aScale: Double = 1);
procedure SaveToPNG(aData: TsgcGridData; aLines: TsgcGridLineView; const aState: TsgcGridRenderState; aStream: TStream; aWidth, aHeight: Integer; aScale: Double = 1);
procedure SaveToPNG(aData: TsgcGridData; aLines: TsgcGridLineView; const aState: TsgcGridRenderState; const aFileName: string; aWidth, aHeight: Integer; aScale: Double = 1);
```

```cpp
void __fastcall SaveToPNG(TsgcGridData * aData, const TsgcGridRenderState &aState, TStream * aStream, int aWidth, int aHeight, double aScale = 1);
void __fastcall SaveToPNG(TsgcGridData * aData, const TsgcGridRenderState &aState, const UnicodeString aFileName, int aWidth, int aHeight, double aScale = 1);
void __fastcall SaveToPNG(TsgcGridData * aData, TsgcGridLineView * aLines, const TsgcGridRenderState &aState, TStream * aStream, int aWidth, int aHeight, double aScale = 1);
void __fastcall SaveToPNG(TsgcGridData * aData, TsgcGridLineView * aLines, const TsgcGridRenderState &aState, const UnicodeString aFileName, int aWidth, int aHeight, double aScale = 1);
```

### SaveToSVG

Write a frame to a stream or a file, with an optional scale.

```pascal
procedure SaveToSVG(aData: TsgcGridData; const aState: TsgcGridRenderState; aStream: TStream; aWidth, aHeight: Integer; aScale: Double = 1);
procedure SaveToSVG(aData: TsgcGridData; const aState: TsgcGridRenderState; const aFileName: string; aWidth, aHeight: Integer; aScale: Double = 1);
procedure SaveToSVG(aData: TsgcGridData; aLines: TsgcGridLineView; const aState: TsgcGridRenderState; aStream: TStream; aWidth, aHeight: Integer; aScale: Double = 1);
procedure SaveToSVG(aData: TsgcGridData; aLines: TsgcGridLineView; const aState: TsgcGridRenderState; const aFileName: string; aWidth, aHeight: Integer; aScale: Double = 1);
```

```cpp
void __fastcall SaveToSVG(TsgcGridData * aData, const TsgcGridRenderState &aState, TStream * aStream, int aWidth, int aHeight, double aScale = 1);
void __fastcall SaveToSVG(TsgcGridData * aData, const TsgcGridRenderState &aState, const UnicodeString aFileName, int aWidth, int aHeight, double aScale = 1);
void __fastcall SaveToSVG(TsgcGridData * aData, TsgcGridLineView * aLines, const TsgcGridRenderState &aState, TStream * aStream, int aWidth, int aHeight, double aScale = 1);
void __fastcall SaveToSVG(TsgcGridData * aData, TsgcGridLineView * aLines, const TsgcGridRenderState &aState, const UnicodeString aFileName, int aWidth, int aHeight, double aScale = 1);
```

### VisibleLineRange

Line view geometry: the visible lines without the group panel and the footer, the width of the group chevrons, the width that does not scroll and the full width.

```pascal
function VisibleLineRange(aLineCount, aHeight: Integer; aScale, aScrollY: Double; out aFirst, aLast: Integer): Boolean;
```

```cpp
bool __fastcall VisibleLineRange(int aLineCount, int aHeight, double aScale, double aScrollY, int &aFirst, int &aLast);
```

### GutterWidth

Line view geometry: the visible lines without the group panel and the footer, the width of the group chevrons, the width that does not scroll and the full width.

```pascal
function GutterWidth(aLines: TsgcGridLineView): Integer;
```

```cpp
int __fastcall GutterWidth(TsgcGridLineView * aLines);
```

### FrozenWidth

Line view geometry: the visible lines without the group panel and the footer, the width of the group chevrons, the width that does not scroll and the full width.

```pascal
function FrozenWidth(aColumns: TsgcGridColumns; aLines: TsgcGridLineView; const aState: TsgcGridRenderState): Integer;
```

```cpp
int __fastcall FrozenWidth(TsgcGridColumns * aColumns, TsgcGridLineView * aLines, const TsgcGridRenderState &aState);
```

### GroupPanelDropIndex

The drop slot on the group panel, the bounds of a chip, and the painting of the dragged chip, for hosts that drag headers to the group panel.

```pascal
function GroupPanelDropIndex(aLines: TsgcGridLineView; const aState: TsgcGridRenderState; aX: Double): Integer;
```

```cpp
int __fastcall GroupPanelDropIndex(TsgcGridLineView * aLines, const TsgcGridRenderState &aState, double aX);
```

### PaintDragChip

The drop slot on the group panel, the bounds of a chip, and the painting of the dragged chip, for hosts that drag headers to the group panel.

```pascal
procedure PaintDragChip(aCanvas: TsgcUICanvas; const aCaption: string; aX, aY, aScale: Double);
```

```cpp
void __fastcall PaintDragChip(TsgcUICanvas * aCanvas, const UnicodeString aCaption, double aX, double aY, double aScale);
```

### GroupText

The caption of a group row, OnGetGroupText applied.

```pascal
function GroupText(aLines: TsgcGridLineView; aGroup: Integer): string;
```

```cpp
UnicodeString __fastcall GroupText(TsgcGridLineView * aLines, int aGroup);
```

**Returns:** string

### GroupChipBounds

The drop slot on the group panel, the bounds of a chip, and the painting of the dragged chip, for hosts that drag headers to the group panel.

```pascal
function GroupChipBounds(aLines: TsgcGridLineView; aIndex: Integer; out aLeft, aTop, aRight, aBottom: Integer): Boolean;
```

```cpp
bool __fastcall GroupChipBounds(TsgcGridLineView * aLines, int aIndex, int &aLeft, int &aTop, int &aRight, int &aBottom);
```

### PrepareCards

Prepares CardLayout for a viewport aWidth DIPs wide and the view rows of aData, for hosts and print. Every card frame prepares it too. Registered edition only.

```pascal
procedure PrepareCards(aData: TsgcGridData; aWidth: Integer);
procedure PrepareCards(aData: TsgcGridData; aLines: TsgcGridLineView; aWidth: Integer);
```

```cpp
void __fastcall PrepareCards(TsgcGridData * aData, int aWidth);
void __fastcall PrepareCards(TsgcGridData * aData, TsgcGridLineView * aLines, int aWidth);
```

### HeaderBlockHeight

Height in DIPs of the band rows, the column header and the filter row. All editions.

```pascal
function HeaderBlockHeight: Integer;
```

```cpp
int __fastcall HeaderBlockHeight();
```

**Returns:** Integer

### EffectiveRowHeight

The row and header heights after RowLines and HeaderLines; exactly RowHeight and HeaderHeight when both are 1. Every geometry of the grids uses them. All editions.

```pascal
function EffectiveRowHeight: Integer;
```

```cpp
int __fastcall EffectiveRowHeight();
```

**Returns:** Integer

### EffectiveHeaderHeight

The row and header heights after RowLines and HeaderLines; exactly RowHeight and HeaderHeight when both are 1. Every geometry of the grids uses them. All editions.

```pascal
function EffectiveHeaderHeight: Integer;
```

```cpp
int __fastcall EffectiveHeaderHeight();
```

**Returns:** Integer

### TopAreaHeight

Height in DIPs of the find panel and the group panel above the header block. All editions.

```pascal
function TopAreaHeight: Integer;
```

```cpp
int __fastcall TopAreaHeight();
```

**Returns:** Integer

### FindBoxBounds

The text box of the find panel, relative to the viewport. All editions.

```pascal
procedure FindBoxBounds(aViewWidth: Double; out aLeft, aTop, aRight, aBottom: Double);
```

```cpp
void __fastcall FindBoxBounds(double aViewWidth, double &aLeft, double &aTop, double &aRight, double &aBottom);
```

### FilterRowCellBounds

The editable part of the filter row cell of a column. False without filter row, or for a hidden, image or sparkline column. All editions.

```pascal
function FilterRowCellBounds(aColumns: TsgcGridColumns; aLines: TsgcGridLineView; const aState: TsgcGridRenderState; aCol: Integer; out aLeft, aTop, aRight, aBottom: Double): Boolean;
```

```cpp
bool __fastcall FilterRowCellBounds(TsgcGridColumns * aColumns, TsgcGridLineView * aLines, const TsgcGridRenderState &aState, int aCol, double &aLeft, double &aTop, double &aRight, double &aBottom);
```

**Returns:** Boolean

### HeaderDropIndex

The drop slot of a dragged column at aX, limited to its frozen side and band; -1 for a hidden or unknown column. All editions.

```pascal
function HeaderDropIndex(aColumns: TsgcGridColumns; aLines: TsgcGridLineView; const aState: TsgcGridRenderState; aCol: Integer; aX: Double): Integer;
```

```cpp
int __fastcall HeaderDropIndex(TsgcGridColumns * aColumns, TsgcGridLineView * aLines, const TsgcGridRenderState &aState, int aCol, double aX);
```

**Returns:** Integer

### HeaderDropX

The x position in DIPs of a drop slot, -1 when invalid. All editions.

```pascal
function HeaderDropX(aColumns: TsgcGridColumns; aLines: TsgcGridLineView; const aState: TsgcGridRenderState; aIndex: Integer): Double;
```

```cpp
double __fastcall HeaderDropX(TsgcGridColumns * aColumns, TsgcGridLineView * aLines, const TsgcGridRenderState &aState, int aIndex);
```

**Returns:** Double

### PaintColumnDropMarker

Paints the column drop marker. All editions.

```pascal
procedure PaintColumnDropMarker(aCanvas: TsgcUICanvas; aX, aTop, aBottom, aScale: Double);
```

```cpp
void __fastcall PaintColumnDropMarker(TsgcUICanvas * aCanvas, double aX, double aTop, double aBottom, double aScale);
```

### BestFitWidth

The width in DIPs that fits the header and up to aSampleRows cells of a column, without changing it. All editions. See Best Fit.

```pascal
function BestFitWidth(aData: TsgcGridData; aLines: TsgcGridLineView; aCol: Integer; aSampleRows: Integer = 1000): Integer;
```

```cpp
int __fastcall BestFitWidth(TsgcGridData * aData, TsgcGridLineView * aLines, int aCol, int aSampleRows = 1000);
```

**Returns:** Integer

### TagCellHint

The visible tags of a gcdTags cell joined by ', ' when the cell, at the width aWidth in DIPs, does not draw all of them; empty when every tag fits and for the other columns. The grids show it as the hint. All editions. See Cell Types.

```pascal
function TagCellHint(aData: TsgcGridData; aRow, aCol, aWidth: Integer): string;
```

```cpp
UnicodeString __fastcall TagCellHint(TsgcGridData * aData, int aRow, int aCol, int aWidth);
```

**Returns:** string

### CellHintText

The hint of a data cell: the tag hint when there is one, else with aTruncated the full text when it does not fit aWidth in DIPs (styled font and wrapped lines included), else empty. All editions.

```pascal
function CellHintText(aData: TsgcGridData; aRow, aCol, aWidth: Integer; aTruncated: Boolean): string;
```

```cpp
UnicodeString __fastcall CellHintText(TsgcGridData * aData, int aRow, int aCol, int aWidth, bool aTruncated);
```

**Returns:** string

### HeaderHintText

The caption of a column when it does not fit aWidth (HeaderLines aware), else empty. All editions.

```pascal
function HeaderHintText(aData: TsgcGridData; aCol, aWidth: Integer): string;
```

```cpp
UnicodeString __fastcall HeaderHintText(TsgcGridData * aData, int aCol, int aWidth);
```

**Returns:** string

