# TsgcPivotGridRenderer

kind: class
unit: sgcPivotGrid_Render

## Properties

| Delphi | Type |
| --- | --- |
| `Options: TsgcPivotRenderOptions` | [TsgcPivotRenderOptions](./TsgcPivotRenderOptions.md) |
| `FormatRules: TsgcPivotFormatRules` | [TsgcPivotFormatRules](./TsgcPivotFormatRules.md) |
| `GrandTotalCaption: string` | `string` |
| `TotalCaption: string` | `string` |
| `CurrentResult: TsgcPivotResult (read-only)` | [TsgcPivotResult](./TsgcPivotResult.md) |

## Events

| Delphi | Type |
| --- | --- |
| `OnGetCellStyle: TsgcPivotCellStyleEvent` | [TsgcPivotCellStyleEvent](./TsgcPivotCellStyleEvent.md) |
| `OnGetCellText: TsgcPivotCellTextEvent` | [TsgcPivotCellTextEvent](./TsgcPivotCellTextEvent.md) |

## Methods

```pascal
function ColumnKey(aResult: TsgcPivotResult; aDataCol: Integer): string;
function RowHeaderKey(aIndex: Integer): string;
function HeaderRowCount(aResult: TsgcPivotResult): Integer;
function RowHeaderCount(aResult: TsgcPivotResult): Integer;
function RowHeaderWidth(aResult: TsgcPivotResult; const aState: TsgcPivotRenderState; aIndex: Integer): Integer;
function ColumnWidth(aResult: TsgcPivotResult; const aState: TsgcPivotRenderState; aDataCol: Integer): Integer;
function ColumnLeft(aResult: TsgcPivotResult; const aState: TsgcPivotRenderState; aDataCol: Integer): Integer;
function FrozenWidth(aResult: TsgcPivotResult; const aState: TsgcPivotRenderState): Integer;
function FrozenHeight(aResult: TsgcPivotResult): Integer;
function ContentWidth(aResult: TsgcPivotResult; const aState: TsgcPivotRenderState): Integer;
function ContentHeight(aResult: TsgcPivotResult): Integer;
function VisibleRange(aResult: TsgcPivotResult; const aState: TsgcPivotRenderState; aWidth, aHeight: Integer; aScale: Double; out aFirstRow, aLastRow, aFirstCol, aLastCol: Integer): Boolean;
function HitTest(aResult: TsgcPivotResult; const aState: TsgcPivotRenderState; aX, aY: Double): TsgcPivotHitInfo;
procedure Render(aResult: TsgcPivotResult; const aState: TsgcPivotRenderState; aCanvas: TsgcUICanvas; aWidth, aHeight: Integer; aScale: Double);
procedure MeasurePrintLayout(aResult: TsgcPivotResult; const aState: TsgcPivotRenderState; aScale: Double; out aContentWidth, aContentHeight, aRowHeaderWidth, aColumnHeaderHeight: Double);
procedure RenderPrintPage(aResult: TsgcPivotResult; const aState: TsgcPivotRenderState; aCanvas: TsgcUICanvas; aWidth, aHeight: Integer; aScale, aScrollX, aScrollY: Double);
procedure SaveToPNG(aResult: TsgcPivotResult; const aState: TsgcPivotRenderState; aStream: TStream; aWidth: Integer = 0; aHeight: Integer = 0; aScale: Double = 1);
procedure SaveToPNG(aResult: TsgcPivotResult; const aState: TsgcPivotRenderState; const aFileName: string; aWidth: Integer = 0; aHeight: Integer = 0; aScale: Double = 1);
procedure SaveToSVG(aResult: TsgcPivotResult; const aState: TsgcPivotRenderState; aStream: TStream; aWidth: Integer = 0; aHeight: Integer = 0; aScale: Double = 1);
procedure SaveToSVG(aResult: TsgcPivotResult; const aState: TsgcPivotRenderState; const aFileName: string; aWidth: Integer = 0; aHeight: Integer = 0; aScale: Double = 1);
procedure SaveToPNG(aEngine: TsgcPivotEngine; const aState: TsgcPivotRenderState; aStream: TStream; aWidth: Integer = 0; aHeight: Integer = 0; aScale: Double = 1);
procedure SaveToPNG(aEngine: TsgcPivotEngine; const aState: TsgcPivotRenderState; const aFileName: string; aWidth: Integer = 0; aHeight: Integer = 0; aScale: Double = 1);
procedure SaveToSVG(aEngine: TsgcPivotEngine; const aState: TsgcPivotRenderState; aStream: TStream; aWidth: Integer = 0; aHeight: Integer = 0; aScale: Double = 1);
procedure SaveToSVG(aEngine: TsgcPivotEngine; const aState: TsgcPivotRenderState; const aFileName: string; aWidth: Integer = 0; aHeight: Integer = 0; aScale: Double = 1);
function GetGrandTotalCaption: string;
function GetTotalCaption: string;
```

