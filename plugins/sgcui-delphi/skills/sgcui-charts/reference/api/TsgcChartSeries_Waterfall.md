# TsgcChartSeries_Waterfall

unit: sgcCharts_Series_Business

Add `sgcCharts_Series_Business` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcCharts_Series_Business

**TsgcChartSeries_Waterfall** descends from TsgcChartSeries_XY and shows how a starting value is built up by positive and negative steps: each step is a floating bar from the running total before it to the running total after it, and subtotal and total bars rise from zero to the running total. Use it for a profit bridge, a cash flow or a budget variance. It is available in every edition, Community included.

### Data model

The bars live in the **Buffer** of the series, with one extra column. Y is the change (delta) of a step and extra column 0 is the kind of the bar: 0 a step, 1 a subtotal, 2 a total (**TsgcChartWaterfallKind** `cwkStep`, `cwkSubtotal`, `cwkTotal`). A data source fills the kind through **ExtraFields** (Delphi DataSet) or **ExtraMembers** (.NET Items); a NaN kind is a step. The points are never decimated.

The running totals are computed over the points in buffer order, starting at 0 from the oldest point kept:

- A step goes from the current total to the total plus its delta, which becomes the new total. A NaN delta adds 0.
- A subtotal or a total goes from 0 to the current total and leaves the total unchanged. Subtotals do not reset the total, so the two kinds draw the same bar and differ only in meaning.

The automatic range of the value axis covers the start and the end of every bar, and always includes 0. **AddStep**, **AddSubtotal** and **AddTotal** set X to the X of the newest point plus 1 (0 for an empty buffer), so the bars fit a category axis whose labels name the steps.

### Example: Profit bridge

```pascal
uses
  sgcCharts_Chart, sgcCharts_Series, sgcCharts_Series_Business;

procedure AddProfitBridge(aChart: TsgcChart);
var
  oFall: TsgcChartSeries_Waterfall;
begin
  oFall := TsgcChartSeries_Waterfall.Create(aChart.Owner);
  oFall.Chart := aChart;
  oFall.Title := 'Profit';
  oFall.AddStep(420);   // revenue
  oFall.AddStep(-180);  // cost of sales
  oFall.AddSubtotal;    // gross profit = 240
  oFall.AddStep(-95);   // operating expenses
  oFall.AddStep(15);    // other income
  oFall.AddTotal;       // net profit = 160
end;
```

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `Decimation: TsgcChartDecimation` | [TsgcChartDecimation](../types/TsgcChartDecimation.md) | `__property TsgcChartDecimation Decimation;` | Default `dmNone`. |
| `UpColor: TsgcUIColor` | `TsgcUIColor` | `__property TsgcUIColor UpColor;` | Colour of a step that increases the total. Default 0, the up colour of the candlestick series. |
| `DownColor: TsgcUIColor` | `TsgcUIColor` | `__property TsgcUIColor DownColor;` | Colour of a step that decreases the total. Default 0, the down colour of the candlestick series. |
| `TotalColor: TsgcUIColor` | `TsgcUIColor` | `__property TsgcUIColor TotalColor;` | Colour of the subtotal and total bars. Default 0, the colour of the series. |
| `ShowConnectors: Boolean` | `Boolean` | `__property bool ShowConnectors;` | Draws a thin line, in the series colour at half opacity, from the end of each bar to the next bar. Default True. |
| `BarWidthPercent: Integer` | `Integer` | `__property int BarWidthPercent;` | Width of a bar as a percent of the slot of one X step. Default 70. |
| `Buffer: TsgcChartBuffer (read-only)` | [TsgcChartBuffer](../types/TsgcChartBuffer.md) | `__property TsgcChartBuffer * Buffer /* read-only */;` |  |
| `Capacity: Integer` | `Integer` | `__property int Capacity;` |  |
| `BufferMode: TsgcChartBufferMode` | [TsgcChartBufferMode](../types/TsgcChartBufferMode.md) | `__property TsgcChartBufferMode BufferMode;` |  |
| `FormatSettings: TFormatSettings (read-only)` | `TFormatSettings` | `__property TFormatSettings FormatSettings /* read-only */;` |  |
| `DataSourceCount: Integer (read-only)` | `Integer` | `__property int DataSourceCount /* read-only */;` |  |
| `DataSources[Index: Integer]: TComponent (read-only)` | `TComponent` | `__property TComponent * DataSources[Index: Integer] /* read-only */;` |  |
| `Index: Integer` | `Integer` | `__property int Index;` |  |
| `Chart: TsgcChart` | [TsgcChart](../types/TsgcChart.md) | `__property TsgcChart * Chart;` |  |
| `Title: string` | `string` | `__property UnicodeString Title;` |  |
| `Color: TsgcUIColor` | `TsgcUIColor` | `__property TsgcUIColor Color;` |  |
| `Visible: Boolean` | `Boolean` | `__property bool Visible;` |  |
| `ShowInLegend: Boolean` | `Boolean` | `__property bool ShowInLegend;` |  |
| `AxisX: string` | `string` | `__property UnicodeString AxisX;` |  |
| `AxisY: string` | `string` | `__property UnicodeString AxisY;` |  |
| `LastValueMarker: TsgcChartLastValueMarker` | [TsgcChartLastValueMarker](../types/TsgcChartLastValueMarker.md) | `__property TsgcChartLastValueMarker * LastValueMarker;` |  |
| `BidAskBand: TsgcChartBidAskBand` | [TsgcChartBidAskBand](../types/TsgcChartBidAskBand.md) | `__property TsgcChartBidAskBand * BidAskBand;` |  |

## Methods

Delphi

```pascal
procedure AddStep(const aY: Double);
procedure AddSubtotal;
procedure AddTotal;
function PointKind(aIndex: Integer): TsgcChartWaterfallKind;
function RunningTotal(aIndex: Integer): Double;
function UpColorValue: TsgcUIColor;
function DownColorValue: TsgcUIColor;
function TotalColorValue: TsgcUIColor;
procedure Draw(aCanvas: TsgcUICanvas; aXAxis, aYAxis: TsgcChartAxis; const aPlot: TsgcUIRect; aScale: Double);
procedure DrawLegendSymbol(aCanvas: TsgcUICanvas; const aRect: TsgcUIRect; aScale: Double);
function GetDataRange(var aXMin, aXMax, aYMin, aYMax: Double): Boolean;
procedure AddXY(const aX, aY: Double);
procedure AddY(const aY: Double);
procedure Clear;
procedure RegisterDataSource(aSource: TComponent);
procedure UnregisterDataSource(aSource: TComponent);
procedure Changed;
function EffectiveColor: TsgcUIColor;
function XAxis: TsgcChartAxis;
function YAxis: TsgcChartAxis;
procedure GetPlotMargin(out aXLow, aXHigh, aYLow, aYHigh: Double);
function LegendText: string;
function PlotMode: TsgcChartPlotMode;
procedure DrawArea(aCanvas: TsgcUICanvas; const aRect: TsgcUIRect; const aSeries: TsgcChartSeriesArray; aCount: Integer; aScale: Double);
function HitTestArea(const aRect: TsgcUIRect; const aSeries: TsgcChartSeriesArray; aCount: Integer; X, Y: Double; var aHit: TsgcChartHitInfo): Boolean;
function HitTestPoint(const aPlot: TsgcUIRect; X, Y: Double; var aHit: TsgcChartHitInfo): Boolean;
function TooltipText(const aHit: TsgcChartHitInfo): string;
procedure AreaClick(const aHit: TsgcChartHitInfo);
function LegendItemCount: Integer;
procedure MeasureLegendItem(aCanvas: TsgcUICanvas; aItem: Integer; const aFont: TsgcUIFontStyle; aScale: Double; out aWidth, aHeight: Double);
procedure DrawLegendItem(aCanvas: TsgcUICanvas; aItem: Integer; const aRect: TsgcUIRect; const aFont: TsgcUIFontStyle; aScale: Double);
function GetDataCategories(aAxis: TsgcChartAxis; aList: TStrings): Boolean;
```

C++Builder

```cpp
void __fastcall AddStep(const double aY);
void __fastcall AddSubtotal();
void __fastcall AddTotal();
TsgcChartWaterfallKind __fastcall PointKind(int aIndex);
double __fastcall RunningTotal(int aIndex);
TsgcUIColor __fastcall UpColorValue();
TsgcUIColor __fastcall DownColorValue();
TsgcUIColor __fastcall TotalColorValue();
void __fastcall Draw(TsgcUICanvas * aCanvas, TsgcChartAxis * aXAxis, TsgcChartAxis * aYAxis, const TsgcUIRect &aPlot, double aScale);
void __fastcall DrawLegendSymbol(TsgcUICanvas * aCanvas, const TsgcUIRect &aRect, double aScale);
bool __fastcall GetDataRange(double &aXMin, double &aXMax, double &aYMin, double &aYMax);
void __fastcall AddXY(const double aX, const double aY);
void __fastcall AddY(const double aY);
void __fastcall Clear();
void __fastcall RegisterDataSource(TComponent * aSource);
void __fastcall UnregisterDataSource(TComponent * aSource);
void __fastcall Changed();
TsgcUIColor __fastcall EffectiveColor();
TsgcChartAxis * __fastcall XAxis();
TsgcChartAxis * __fastcall YAxis();
void __fastcall GetPlotMargin(double &aXLow, double &aXHigh, double &aYLow, double &aYHigh);
UnicodeString __fastcall LegendText();
TsgcChartPlotMode __fastcall PlotMode();
void __fastcall DrawArea(TsgcUICanvas * aCanvas, const TsgcUIRect &aRect, const TsgcChartSeriesArray aSeries, int aCount, double aScale);
bool __fastcall HitTestArea(const TsgcUIRect &aRect, const TsgcChartSeriesArray aSeries, int aCount, double X, double Y, TsgcChartHitInfo &aHit);
bool __fastcall HitTestPoint(const TsgcUIRect &aPlot, double X, double Y, TsgcChartHitInfo &aHit);
UnicodeString __fastcall TooltipText(const TsgcChartHitInfo &aHit);
void __fastcall AreaClick(const TsgcChartHitInfo &aHit);
int __fastcall LegendItemCount();
void __fastcall MeasureLegendItem(TsgcUICanvas * aCanvas, int aItem, const TsgcUIFontStyle &aFont, double aScale, double &aWidth, double &aHeight);
void __fastcall DrawLegendItem(TsgcUICanvas * aCanvas, int aItem, const TsgcUIRect &aRect, const TsgcUIFontStyle &aFont, double aScale);
bool __fastcall GetDataCategories(TsgcChartAxis * aAxis, TStrings * aList);
```

| Methods | Description |
| --- | --- |
| `AddStep` | Appends a step of delta aY. |
| `AddSubtotal` | Appends a subtotal bar showing the running total. |
| `AddTotal` | Appends a total bar showing the running total. |
| `PointKind` | The kind of point aIndex of **Buffer**. |
| `RunningTotal` | The running total after point aIndex of **Buffer**. |
| `UpColorValue` | The colours actually drawn, with the automatic colour resolved when the property is 0. |
| `DownColorValue` | The colours actually drawn, with the automatic colour resolved when the property is 0. |
| `TotalColorValue` | The colours actually drawn, with the automatic colour resolved when the property is 0. |

## Method details

### AddStep

Appends a step of delta aY.

```pascal
procedure AddStep(const aY: Double);
```

```cpp
void __fastcall AddStep(const double aY);
```

### AddSubtotal

Appends a subtotal bar showing the running total.

```pascal
procedure AddSubtotal;
```

```cpp
void __fastcall AddSubtotal();
```

### AddTotal

Appends a total bar showing the running total.

```pascal
procedure AddTotal;
```

```cpp
void __fastcall AddTotal();
```

### PointKind

The kind of point aIndex of **Buffer**.

```pascal
function PointKind(aIndex: Integer): TsgcChartWaterfallKind;
```

```cpp
TsgcChartWaterfallKind __fastcall PointKind(int aIndex);
```

**Returns:** TsgcChartWaterfallKind

### RunningTotal

The running total after point aIndex of **Buffer**.

```pascal
function RunningTotal(aIndex: Integer): Double;
```

```cpp
double __fastcall RunningTotal(int aIndex);
```

**Returns:** Double

### UpColorValue

The colours actually drawn, with the automatic colour resolved when the property is 0.

```pascal
function UpColorValue: TsgcUIColor;
```

```cpp
TsgcUIColor __fastcall UpColorValue();
```

**Returns:** TsgcUIColor

### DownColorValue

The colours actually drawn, with the automatic colour resolved when the property is 0.

```pascal
function DownColorValue: TsgcUIColor;
```

```cpp
TsgcUIColor __fastcall DownColorValue();
```

**Returns:** TsgcUIColor

### TotalColorValue

The colours actually drawn, with the automatic colour resolved when the property is 0.

```pascal
function TotalColorValue: TsgcUIColor;
```

```cpp
TsgcUIColor __fastcall TotalColorValue();
```

**Returns:** TsgcUIColor

