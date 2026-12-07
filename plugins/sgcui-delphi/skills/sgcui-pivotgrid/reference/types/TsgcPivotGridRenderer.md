# TsgcPivotGridRenderer

kind: class
unit: sgcPivotGrid_Render

## Overview

**Unit:** sgcPivotGrid_Render

**TsgcPivotGridRenderer** draws a pivot result on any sgcUICore canvas, and is what the VCL and FMX grids use. On its own it produces the headless PNG and SVG output. Create it with `Create(aOptions: TsgcPivotRenderOptions = nil; aFormatRulesOwner: TPersistent = nil)`. In C++ pass NULL for both. See Quick Start headless.

### Helpers

| Routine | Description |
| --- | --- |
| sgcPivotRenderState | An empty TsgcPivotRenderState: no scrolling, selection, hover or column width overrides. |
| sgcPivotSetColumnWidth(var aState, aKey, aWidth) | Sets the width in DIPs of the data column whose ColumnKey is aKey. |

## Properties

| Delphi | Type | Description |
| --- | --- | --- |
| `Options: TsgcPivotRenderOptions` | [TsgcPivotRenderOptions](./TsgcPivotRenderOptions.md) | RowLayout, RowHeight, HeaderHeight, IndentWidth, MinColumnWidth, MaxColumnWidth, AutoColumnWidths, GridLines, AlternateRows, TotalsBold, ShowExpandButtons, RepeatItemLabels, BlankRowAfterItem, Theme, AccentColor and FontSize, with the same meaning and defaults as on TsgcVCLPivotGrid. |
| `FormatRules: TsgcPivotFormatRules` | [TsgcPivotFormatRules](./TsgcPivotFormatRules.md) | The conditional format rules. |
| `GrandTotalCaption: string` | `string` | The captions of the grand totals and of the bottom subtotals. The engine overloads of SaveToPNG and SaveToSVG copy GrandTotalCaption from the engine. |
| `TotalCaption: string` | `string` | The captions of the grand totals and of the bottom subtotals. The engine overloads of SaveToPNG and SaveToSVG copy GrandTotalCaption from the engine. |
| `CurrentResult: TsgcPivotResult (read-only)` | [TsgcPivotResult](./TsgcPivotResult.md) | Read only. The result of the last Render. |

## Events

| Delphi | Type | Description |
| --- | --- | --- |
| `OnGetCellStyle: TsgcPivotCellStyleEvent` | [TsgcPivotCellStyleEvent](./TsgcPivotCellStyleEvent.md) | The colours and the bold state of a data cell, after the format rules. |
| `OnGetCellText: TsgcPivotCellTextEvent` | [TsgcPivotCellTextEvent](./TsgcPivotCellTextEvent.md) | The text of a data cell: the formatted value, or the EmptyText of the result when the cell is empty. |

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

| Methods | Description |
| --- | --- |
| `ColumnKey` | The key of a data column, used by the column width overrides. |
| `FrozenWidth` | The size of the row headers and of the column headers. |
| `FrozenHeight` | The size of the row headers and of the column headers. |
| `ContentWidth` | The size of the whole content in DIPs. |
| `ContentHeight` | The size of the whole content in DIPs. |
| `VisibleRange` | The first and last visible row items and data columns of a viewport. |
| `HitTest` | The part under a point. |
| `Render` | Draws the visible part of a result, aWidth and aHeight in device pixels, aScale device pixels per DIP. |
| `SaveToPNG` | The whole content as an image, 0 is the content size. The engine overloads lock the engine while they draw. |
| `SaveToSVG` | The whole content as an image, 0 is the content size. The engine overloads lock the engine while they draw. |

## Method details

### ColumnKey

The key of a data column, used by the column width overrides.

```pascal
function ColumnKey(aResult: TsgcPivotResult; aDataCol: Integer): string;
```

```cpp
UnicodeString __fastcall ColumnKey(TsgcPivotResult * aResult, int aDataCol);
```

**Returns:** string

### FrozenWidth

The size of the row headers and of the column headers.

```pascal
function FrozenWidth(aResult: TsgcPivotResult; const aState: TsgcPivotRenderState): Integer;
```

```cpp
int __fastcall FrozenWidth(TsgcPivotResult * aResult, const TsgcPivotRenderState &aState);
```

**Returns:** Integer

### FrozenHeight

The size of the row headers and of the column headers.

```pascal
function FrozenHeight(aResult: TsgcPivotResult): Integer;
```

```cpp
int __fastcall FrozenHeight(TsgcPivotResult * aResult);
```

**Returns:** Integer

### ContentWidth

The size of the whole content in DIPs.

```pascal
function ContentWidth(aResult: TsgcPivotResult; const aState: TsgcPivotRenderState): Integer;
```

```cpp
int __fastcall ContentWidth(TsgcPivotResult * aResult, const TsgcPivotRenderState &aState);
```

**Returns:** Integer

### ContentHeight

The size of the whole content in DIPs.

```pascal
function ContentHeight(aResult: TsgcPivotResult): Integer;
```

```cpp
int __fastcall ContentHeight(TsgcPivotResult * aResult);
```

**Returns:** Integer

### VisibleRange

The first and last visible row items and data columns of a viewport.

```pascal
function VisibleRange(aResult: TsgcPivotResult; const aState: TsgcPivotRenderState; aWidth, aHeight: Integer; aScale: Double; out aFirstRow, aLastRow, aFirstCol, aLastCol: Integer): Boolean;
```

```cpp
bool __fastcall VisibleRange(TsgcPivotResult * aResult, const TsgcPivotRenderState &aState, int aWidth, int aHeight, double aScale, int &aFirstRow, int &aLastRow, int &aFirstCol, int &aLastCol);
```

**Returns:** Boolean

### HitTest

The part under a point.

```pascal
function HitTest(aResult: TsgcPivotResult; const aState: TsgcPivotRenderState; aX, aY: Double): TsgcPivotHitInfo;
```

```cpp
TsgcPivotHitInfo __fastcall HitTest(TsgcPivotResult * aResult, const TsgcPivotRenderState &aState, double aX, double aY);
```

**Returns:** TsgcPivotHitInfo

### Render

Draws the visible part of a result, aWidth and aHeight in device pixels, aScale device pixels per DIP.

```pascal
procedure Render(aResult: TsgcPivotResult; const aState: TsgcPivotRenderState; aCanvas: TsgcUICanvas; aWidth, aHeight: Integer; aScale: Double);
```

```cpp
void __fastcall Render(TsgcPivotResult * aResult, const TsgcPivotRenderState &aState, TsgcUICanvas * aCanvas, int aWidth, int aHeight, double aScale);
```

### SaveToPNG

The whole content as an image, 0 is the content size. The engine overloads lock the engine while they draw.

```pascal
procedure SaveToPNG(aResult: TsgcPivotResult; const aState: TsgcPivotRenderState; aStream: TStream; aWidth: Integer = 0; aHeight: Integer = 0; aScale: Double = 1);
procedure SaveToPNG(aResult: TsgcPivotResult; const aState: TsgcPivotRenderState; const aFileName: string; aWidth: Integer = 0; aHeight: Integer = 0; aScale: Double = 1);
procedure SaveToPNG(aEngine: TsgcPivotEngine; const aState: TsgcPivotRenderState; aStream: TStream; aWidth: Integer = 0; aHeight: Integer = 0; aScale: Double = 1);
procedure SaveToPNG(aEngine: TsgcPivotEngine; const aState: TsgcPivotRenderState; const aFileName: string; aWidth: Integer = 0; aHeight: Integer = 0; aScale: Double = 1);
```

```cpp
void __fastcall SaveToPNG(TsgcPivotResult * aResult, const TsgcPivotRenderState &aState, TStream * aStream, int aWidth = 0, int aHeight = 0, double aScale = 1);
void __fastcall SaveToPNG(TsgcPivotResult * aResult, const TsgcPivotRenderState &aState, const UnicodeString aFileName, int aWidth = 0, int aHeight = 0, double aScale = 1);
void __fastcall SaveToPNG(TsgcPivotEngine * aEngine, const TsgcPivotRenderState &aState, TStream * aStream, int aWidth = 0, int aHeight = 0, double aScale = 1);
void __fastcall SaveToPNG(TsgcPivotEngine * aEngine, const TsgcPivotRenderState &aState, const UnicodeString aFileName, int aWidth = 0, int aHeight = 0, double aScale = 1);
```

### SaveToSVG

The whole content as an image, 0 is the content size. The engine overloads lock the engine while they draw.

```pascal
procedure SaveToSVG(aResult: TsgcPivotResult; const aState: TsgcPivotRenderState; aStream: TStream; aWidth: Integer = 0; aHeight: Integer = 0; aScale: Double = 1);
procedure SaveToSVG(aResult: TsgcPivotResult; const aState: TsgcPivotRenderState; const aFileName: string; aWidth: Integer = 0; aHeight: Integer = 0; aScale: Double = 1);
procedure SaveToSVG(aEngine: TsgcPivotEngine; const aState: TsgcPivotRenderState; aStream: TStream; aWidth: Integer = 0; aHeight: Integer = 0; aScale: Double = 1);
procedure SaveToSVG(aEngine: TsgcPivotEngine; const aState: TsgcPivotRenderState; const aFileName: string; aWidth: Integer = 0; aHeight: Integer = 0; aScale: Double = 1);
```

```cpp
void __fastcall SaveToSVG(TsgcPivotResult * aResult, const TsgcPivotRenderState &aState, TStream * aStream, int aWidth = 0, int aHeight = 0, double aScale = 1);
void __fastcall SaveToSVG(TsgcPivotResult * aResult, const TsgcPivotRenderState &aState, const UnicodeString aFileName, int aWidth = 0, int aHeight = 0, double aScale = 1);
void __fastcall SaveToSVG(TsgcPivotEngine * aEngine, const TsgcPivotRenderState &aState, TStream * aStream, int aWidth = 0, int aHeight = 0, double aScale = 1);
void __fastcall SaveToSVG(TsgcPivotEngine * aEngine, const TsgcPivotRenderState &aState, const UnicodeString aFileName, int aWidth = 0, int aHeight = 0, double aScale = 1);
```

