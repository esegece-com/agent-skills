# TsgcChartSeries_Bubble

unit: sgcCharts_Series_Business

Add `sgcCharts_Series_Business` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcCharts_Series_Business

**TsgcChartSeries_Bubble** descends from TsgcChartSeries_XY and draws one bubble per point: X and Y place the bubble and a third value, the size, sets its diameter. Use it to compare three measures at once, for example revenue, margin and headcount per product. It is available in every edition, Community included.

### Data model

The points live in the **Buffer** of the series, with one extra column: Y is the value and extra column 0 is the size. Add points with **AddBubble**, or load them from a data source whose **ExtraFields** (Delphi DataSet) or **ExtraMembers** (.NET Items) names the size field. A point added with **AddXY** has a NaN size and no bubble. The hit test, the tooltip and the keyboard navigation read the Y column. The points are never decimated, so the size column stays aligned with X and Y.

The diameters are scaled between **MinBubbleSize** and **MaxBubbleSize** over the smallest and largest size of the series. With f = (Size - SizeMin) / (SizeMax - SizeMin):

- `cbsArea` (default): diameter = Sqrt(Min² + (Max² - Min²) * f). The area grows linearly with the size, which is how readers compare bubbles.
- `cbsDiameter`: diameter = Min + (Max - Min) * f.

When every size is equal, every bubble gets **MaxBubbleSize**. A NaN or negative size draws no bubble.

### Example: Products by revenue, margin and headcount

```pascal
uses
  sgcCharts_Chart, sgcCharts_Series, sgcCharts_Series_Business;

procedure AddProducts(aChart: TsgcChart);
var
  oBubble: TsgcChartSeries_Bubble;
begin
  oBubble := TsgcChartSeries_Bubble.Create(aChart.Owner);
  oBubble.Chart := aChart;
  oBubble.Title := 'Products';
  oBubble.MaxBubbleSize := 60;
  // X = revenue, Y = margin %, size = headcount
  oBubble.AddBubble(120, 18, 12);
  oBubble.AddBubble(340, 24, 40);
  oBubble.AddBubble(80, 31, 6);
  oBubble.AddBubble(260, 12, 25);
end;
```

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `Decimation: TsgcChartDecimation` | [TsgcChartDecimation](../types/TsgcChartDecimation.md) | `__property TsgcChartDecimation Decimation;` | Default `dmNone`. |
| `Markers: TsgcChartSeriesMarkers` | [TsgcChartSeriesMarkers](../types/TsgcChartSeriesMarkers.md) | `__property TsgcChartSeriesMarkers * Markers;` | **Shape** sets the bubble shape (default `cmsCircle`). **Size** is not used, since the data gives the size. **Visible** False hides the bubbles. See TsgcChartSeriesMarkers. |
| `MinBubbleSize: Integer` | `Integer` | `__property int MinBubbleSize;` | Diameter of the smallest bubble in device pixels at scale 1. Default 4. |
| `MaxBubbleSize: Integer` | `Integer` | `__property int MaxBubbleSize;` | Diameter of the largest bubble in device pixels at scale 1. Default 40. |
| `SizeMode: TsgcChartBubbleSizeMode` | [TsgcChartBubbleSizeMode](../types/TsgcChartBubbleSizeMode.md) | `__property TsgcChartBubbleSizeMode SizeMode;` | `cbsArea` (default) or `cbsDiameter`, see above. |
| `FillOpacity: Double` | `Double` | `__property double FillOpacity;` | Opacity of the bubble fill, 0 to 1. Default 0.6, so overlapping bubbles stay visible. |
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
procedure AddBubble(const aX, aY, aSize: Double);
procedure GetPlotMargin(out aXLow, aXHigh, aYLow, aYHigh: Double);
function BubbleDiameter(const aSize, aSizeMin, aSizeMax, aScale: Double): Double;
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
void __fastcall AddBubble(const double aX, const double aY, const double aSize);
void __fastcall GetPlotMargin(double &aXLow, double &aXHigh, double &aYLow, double &aYHigh);
double __fastcall BubbleDiameter(const double aSize, const double aSizeMin, const double aSizeMax, const double aScale);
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
| `AddBubble` | Appends one bubble and calls **Changed**. |
| `BubbleDiameter` | The diameter in device pixels of a bubble of aSize when the sizes of the series go from aSizeMin to aSizeMax, at scale aScale. NaN for a NaN or negative size. |

## Method details

### AddBubble

Appends one bubble and calls **Changed**.

```pascal
procedure AddBubble(const aX, aY, aSize: Double);
```

```cpp
void __fastcall AddBubble(const double aX, const double aY, const double aSize);
```

### BubbleDiameter

The diameter in device pixels of a bubble of aSize when the sizes of the series go from aSizeMin to aSizeMax, at scale aScale. NaN for a NaN or negative size.

```pascal
function BubbleDiameter(const aSize, aSizeMin, aSizeMax, aScale: Double): Double;
```

```cpp
double __fastcall BubbleDiameter(const double aSize, const double aSizeMin, const double aSizeMax, const double aScale);
```

**Returns:** Double

