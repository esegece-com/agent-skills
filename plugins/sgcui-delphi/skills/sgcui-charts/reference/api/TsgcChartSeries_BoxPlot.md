# TsgcChartSeries_BoxPlot

unit: sgcCharts_Series_Business

Add `sgcCharts_Series_Business` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcCharts_Series_Business

**TsgcChartSeries_BoxPlot** descends from TsgcChartSeries_XY and draws one box and whisker per X: a box from the first to the third quartile with a line at the median, whiskers down to the minimum and up to the maximum, an optional mean marker and the outliers as circles. Use it to compare the spread of several samples, for example the response times per server or the cycle times per shift. It is available in every edition, Community included.

### Data model

The boxes live in the **Buffer** of the series, with five extra columns. Y is the median, so the hit test, the tooltip and the keyboard navigation read the median. The extra columns are, in order:

| Column | Value |
| --- | --- |
| 0 | Min, the end of the lower whisker |
| 1 | Q1, the bottom of the box |
| 2 | Q3, the top of the box |
| 3 | Max, the end of the upper whisker |
| 4 | Mean, NaN when unknown |

Give the summary yourself with **AddBox**, or pass the raw sample to **AddValues** and let the series compute it. A data source fills the columns through **ExtraFields** (Delphi DataSet) or **ExtraMembers** (.NET Items) in the order `Min;Q1;Q3;Max`, plus an optional fifth `Mean` field, with Y as the median. A NaN Min or Max skips its whisker. The points are never decimated.

The outliers are kept in a list of the series as (X, value) pairs, not in the ring buffer. Only the outliers whose X lies inside the X range of the buffer are drawn, so the outliers of boxes dropped by a full ring buffer disappear with them.

### Quartiles and whiskers

**AddValues** calls **sgcChartQuartiles** (unit sgcCharts_Math), which skips NaN values and computes the quartiles by linear interpolation, the same as Excel `QUARTILE.INC`. With v the values sorted ascending and n their count, for p = 1, 2, 3: k = (p * (n - 1)) div 4, f = ((p * (n - 1)) mod 4) / 4, and Q = v[k] + (v[k + 1] - v[k]) * f (just v[k] when f is 0).

- `cbwTukey` (default): IQR = Q3 - Q1. The lower whisker ends at the smallest value not below Q1 - 1.5 * IQR, the upper one at the largest value not above Q3 + 1.5 * IQR. Every value outside the whiskers is added to the outliers.
- `cbwMinMax`: the whiskers end at the smallest and largest value, and there are no outliers.

**sgcChartQuartiles**(const aValues: array of Double; out aMin, aQ1, aMedian, aQ3, aMax: Double; aTukey: Boolean = False): Boolean returns False, with every output NaN, when no value is left. Call it directly to show the summary in a grid or a tooltip. In .NET it is the static method **sgcCharts_Math.sgcChartQuartiles**, taking a `double[]`.

### Example: Response times of three servers

```pascal
uses
  sgcCharts_Chart, sgcCharts_Series, sgcCharts_Series_Business;

procedure AddResponseTimes(aChart: TsgcChart);
var
  oBox: TsgcChartSeries_BoxPlot;
begin
  oBox := TsgcChartSeries_BoxPlot.Create(aChart.Owner);
  oBox.Chart := aChart;
  oBox.Title := 'Response time (ms)';
  oBox.ShowMean := True;
  // raw samples: quartiles, whiskers and outliers are computed
  oBox.AddValues(0, [12, 15, 14, 18, 16, 13, 17, 15, 48]);
  oBox.AddValues(1, [22, 25, 21, 27, 24, 26, 23, 25]);
  // a summary computed elsewhere: Min, Q1, Median, Q3, Max, Mean
  oBox.AddBox(2, 9, 11, 13, 16, 20, 13.4);
end;
```

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `OutlierCount: Integer (read-only)` | `Integer` | `__property int OutlierCount /* read-only */;` | Number of outliers in the list. |
| `OutlierX[aIndex: Integer]: Double (read-only)` | `Double` | `__property double OutlierX[aIndex: Integer] /* read-only */;` | X and value of outlier aIndex. In .NET they are the methods `OutlierX(aIndex)` and `OutlierY(aIndex)`. |
| `OutlierY[aIndex: Integer]: Double (read-only)` | `Double` | `__property double OutlierY[aIndex: Integer] /* read-only */;` | X and value of outlier aIndex. In .NET they are the methods `OutlierX(aIndex)` and `OutlierY(aIndex)`. |
| `Decimation: TsgcChartDecimation` | [TsgcChartDecimation](../types/TsgcChartDecimation.md) | `__property TsgcChartDecimation Decimation;` | Default `dmNone`. |
| `BoxWidthPercent: Integer` | `Integer` | `__property int BoxWidthPercent;` | Width of a box as a percent of the slot of one X step (1 on a category axis). Default 60. |
| `WhiskerMode: TsgcChartBoxWhiskerMode` | [TsgcChartBoxWhiskerMode](../types/TsgcChartBoxWhiskerMode.md) | `__property TsgcChartBoxWhiskerMode WhiskerMode;` | `cbwTukey` (default) or `cbwMinMax`. Read by **AddValues** only; **AddBox** takes the whiskers as given. |
| `ShowOutliers: Boolean` | `Boolean` | `__property bool ShowOutliers;` | Draws the outliers as circles. Default True. |
| `ShowMean: Boolean` | `Boolean` | `__property bool ShowMean;` | Draws the mean as a filled diamond. Default False. A box with a NaN mean draws no diamond. |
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
procedure AddBox(const aX, aMin, aQ1, aMedian, aQ3, aMax: Double);
procedure AddBox(const aX, aMin, aQ1, aMedian, aQ3, aMax, aMean: Double);
procedure AddValues(const aX: Double; const aValues: array of Double);
procedure Clear;
procedure ClearOutliers;
procedure Draw(aCanvas: TsgcUICanvas; aXAxis, aYAxis: TsgcChartAxis; const aPlot: TsgcUIRect; aScale: Double);
procedure DrawLegendSymbol(aCanvas: TsgcUICanvas; const aRect: TsgcUIRect; aScale: Double);
function GetDataRange(var aXMin, aXMax, aYMin, aYMax: Double): Boolean;
procedure AddXY(const aX, aY: Double);
procedure AddY(const aY: Double);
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
void __fastcall AddBox(const double aX, const double aMin, const double aQ1, const double aMedian, const double aQ3, const double aMax);
void __fastcall AddBox(const double aX, const double aMin, const double aQ1, const double aMedian, const double aQ3, const double aMax, const double aMean);
void __fastcall AddValues(const double aX, const double *aValues, const NativeInt aValues_High);
void __fastcall Clear();
void __fastcall ClearOutliers();
void __fastcall Draw(TsgcUICanvas * aCanvas, TsgcChartAxis * aXAxis, TsgcChartAxis * aYAxis, const TsgcUIRect &aPlot, double aScale);
void __fastcall DrawLegendSymbol(TsgcUICanvas * aCanvas, const TsgcUIRect &aRect, double aScale);
bool __fastcall GetDataRange(double &aXMin, double &aXMax, double &aYMin, double &aYMax);
void __fastcall AddXY(const double aX, const double aY);
void __fastcall AddY(const double aY);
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
| `AddBox` | Appends one box with an unknown (NaN) mean and calls **Changed**. |
| `AddValues` | Computes the five number summary of aValues with **sgcChartQuartiles** (Tukey whiskers when **WhiskerMode** is `cbwTukey`) and the mean, appends the box at aX, and adds the values outside the whiskers to the outliers. NaN values are skipped. In .NET the values are a `params double[]`. |
| `Clear` | Removes the boxes and the outliers. |
| `ClearOutliers` | Removes the outliers only. |

## Method details

### AddBox

Appends one box with an unknown (NaN) mean and calls **Changed**.

```pascal
procedure AddBox(const aX, aMin, aQ1, aMedian, aQ3, aMax: Double);
procedure AddBox(const aX, aMin, aQ1, aMedian, aQ3, aMax, aMean: Double);
```

```cpp
void __fastcall AddBox(const double aX, const double aMin, const double aQ1, const double aMedian, const double aQ3, const double aMax);
void __fastcall AddBox(const double aX, const double aMin, const double aQ1, const double aMedian, const double aQ3, const double aMax, const double aMean);
```

### AddValues

Computes the five number summary of aValues with **sgcChartQuartiles** (Tukey whiskers when **WhiskerMode** is `cbwTukey`) and the mean, appends the box at aX, and adds the values outside the whiskers to the outliers. NaN values are skipped. In .NET the values are a `params double[]`.

```pascal
procedure AddValues(const aX: Double; const aValues: array of Double);
```

```cpp
void __fastcall AddValues(const double aX, const double *aValues, const NativeInt aValues_High);
```

### Clear

Removes the boxes and the outliers.

```pascal
procedure Clear;
```

```cpp
void __fastcall Clear();
```

### ClearOutliers

Removes the outliers only.

```pascal
procedure ClearOutliers;
```

```cpp
void __fastcall ClearOutliers();
```

