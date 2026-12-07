# TsgcGridRenderer

kind: class
unit: sgcGrid_Render

## Properties

| Delphi | Type |
| --- | --- |
| `CardLayout: TsgcGridCardLayout (read-only)` | [TsgcGridCardLayout](./TsgcGridCardLayout.md) |
| `SwipeActions: TsgcGridCardSwipeActions` | [TsgcGridCardSwipeActions](./TsgcGridCardSwipeActions.md) |
| `Bands: TsgcGridBands` | [TsgcGridBands](./TsgcGridBands.md) |
| `Images: TsgcGridImageList` | [TsgcGridImageList](./TsgcGridImageList.md) |
| `Options: TsgcGridRenderOptions` | [TsgcGridRenderOptions](./TsgcGridRenderOptions.md) |
| `CurrentData: TsgcGridData (read-only)` | [TsgcGridData](./TsgcGridData.md) |
| `CurrentNow: Int64 (read-only)` | `Int64` |
| `Fading: Boolean (read-only)` | `Boolean` |
| `ShowHeaderButtons: Boolean` | `Boolean` |
| `FooterSummaries: TsgcGridSummaryCache (read-only)` | [TsgcGridSummaryCache](./TsgcGridSummaryCache.md) |
| `ViewportWidth: Integer` | `Integer` |

## Events

| Delphi | Type |
| --- | --- |
| `OnGetCellStyle: TsgcGridCellStyleEvent` | [TsgcGridCellStyleEvent](./TsgcGridCellStyleEvent.md) |
| `OnGetCellFont: TsgcGridCellFontEvent` | [TsgcGridCellFontEvent](./TsgcGridCellFontEvent.md) |
| `OnGetCellError: TsgcGridCellErrorEvent` | [TsgcGridCellErrorEvent](./TsgcGridCellErrorEvent.md) |
| `OnGetDetailCellStyle: TsgcGridDetailCellStyleEvent` | [TsgcGridDetailCellStyleEvent](./TsgcGridDetailCellStyleEvent.md) |
| `OnGetDetailCellFont: TsgcGridDetailCellFontEvent` | [TsgcGridDetailCellFontEvent](./TsgcGridDetailCellFontEvent.md) |
| `OnGetCardStyle: TsgcGridCardStyleEvent` | [TsgcGridCardStyleEvent](./TsgcGridCardStyleEvent.md) |
| `OnGetCardItem: TsgcGridGetCardItemEvent` | [TsgcGridGetCardItemEvent](./TsgcGridGetCardItemEvent.md) |
| `OnGetCellImage: TsgcGridGetCellImageEvent` | [TsgcGridGetCellImageEvent](./TsgcGridGetCellImageEvent.md) |
| `OnGetRowIndicator: TsgcGridGetRowIndicatorEvent` | [TsgcGridGetRowIndicatorEvent](./TsgcGridGetRowIndicatorEvent.md) |
| `OnGetTagStyle: TsgcGridGetTagStyleEvent` | [TsgcGridGetTagStyleEvent](./TsgcGridGetTagStyleEvent.md) |
| `OnCustomDrawCell: TsgcGridCustomDrawCellEvent` | [TsgcGridCustomDrawCellEvent](./TsgcGridCustomDrawCellEvent.md) |
| `OnGetGroupText: TsgcGridGetGroupTextEvent` | [TsgcGridGetGroupTextEvent](./TsgcGridGetGroupTextEvent.md) |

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

