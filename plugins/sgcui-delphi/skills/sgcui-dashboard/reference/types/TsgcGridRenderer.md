# TsgcGridRenderer

kind: class
unit: sgcGrid_Render

## Properties

| Delphi | Type |
| --- | --- |
| `CardLayout: TsgcGridCardLayout (read-only)` | `TsgcGridCardLayout` |
| `SwipeActions: TsgcGridCardSwipeActions` | `TsgcGridCardSwipeActions` |
| `Bands: TsgcGridBands` | `TsgcGridBands` |
| `Images: TsgcGridImageList` | `TsgcGridImageList` |
| `Options: TsgcGridRenderOptions` | `TsgcGridRenderOptions` |
| `CurrentData: TsgcGridData (read-only)` | `TsgcGridData` |
| `CurrentNow: Int64 (read-only)` | `Int64` |
| `Fading: Boolean (read-only)` | `Boolean` |
| `ShowHeaderButtons: Boolean` | `Boolean` |
| `FooterSummaries: TsgcGridSummaryCache (read-only)` | `TsgcGridSummaryCache` |
| `ViewportWidth: Integer` | `Integer` |

## Events

| Delphi | Type |
| --- | --- |
| `OnGetCellStyle: TsgcGridCellStyleEvent` | `TsgcGridCellStyleEvent` |
| `OnGetCellFont: TsgcGridCellFontEvent` | `TsgcGridCellFontEvent` |
| `OnGetCellError: TsgcGridCellErrorEvent` | `TsgcGridCellErrorEvent` |
| `OnGetDetailCellStyle: TsgcGridDetailCellStyleEvent` | `TsgcGridDetailCellStyleEvent` |
| `OnGetDetailCellFont: TsgcGridDetailCellFontEvent` | `TsgcGridDetailCellFontEvent` |
| `OnGetCardStyle: TsgcGridCardStyleEvent` | `TsgcGridCardStyleEvent` |
| `OnGetCardItem: TsgcGridGetCardItemEvent` | `TsgcGridGetCardItemEvent` |
| `OnGetCellImage: TsgcGridGetCellImageEvent` | `TsgcGridGetCellImageEvent` |
| `OnGetRowIndicator: TsgcGridGetRowIndicatorEvent` | `TsgcGridGetRowIndicatorEvent` |
| `OnGetTagStyle: TsgcGridGetTagStyleEvent` | `TsgcGridGetTagStyleEvent` |
| `OnCustomDrawCell: TsgcGridCustomDrawCellEvent` | `TsgcGridCustomDrawCellEvent` |
| `OnGetGroupText: TsgcGridGetGroupTextEvent` | `TsgcGridGetGroupTextEvent` |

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

