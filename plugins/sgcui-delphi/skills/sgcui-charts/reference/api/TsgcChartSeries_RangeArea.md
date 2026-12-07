# TsgcChartSeries_RangeArea

unit: sgcCharts_Series_Business

Add `sgcCharts_Series_Business` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcCharts_Series_Business

**TsgcChartSeries_RangeArea** descends from TsgcChartSeries_Line and fills the band between a low and a high value at each X. Use it for a min/max envelope, a forecast confidence band, a tolerance corridor or a daily temperature range, often with a line series drawn on top. It is available in every edition, Community included.

### Data model

The points live in the **Buffer** of the series, with one extra column: Y is the high value and extra column 0 is the low value. Add points with **AddRange**, or load them from a data source whose **ExtraFields** (Delphi DataSet) or **ExtraMembers** (.NET Items) names the low field, with Y as the high field. The hit test, the tooltip and the keyboard navigation read the high value. A NaN low is drawn at the high value. The points are never decimated, so the low column stays aligned with X and Y.

The series paints, in this order: the fill (the high path from the first to the last point, joined to the low path walked backwards, in the series colour at **FillOpacity**), the high line, the low line, and the markers of the high and then of the low values. The automatic range of the value axis covers both the low and the high values.

### Example: A forecast with its confidence band

```pascal
uses
  sgcCharts_Chart, sgcCharts_Series, sgcCharts_Series_Business;

procedure AddForecast(aChart: TsgcChart);
var
  oBand: TsgcChartSeries_RangeArea;
  oLine: TsgcChartSeries_Line;
  i: Integer;
  vValue: Double;
begin
  oBand := TsgcChartSeries_RangeArea.Create(aChart.Owner);
  oBand.Chart := aChart;
  oBand.Title := '90% interval';
  oBand.Smooth := True;
  oBand.LineWidth := 0;

  oLine := TsgcChartSeries_Line.Create(aChart.Owner);
  oLine.Chart := aChart;
  oLine.Title := 'Forecast';
  oLine.Smooth := True;

  for i := 0 to 11 do
  begin
    vValue := 100 + i * 5;
    // the band widens with the horizon
    oBand.AddRange(i, vValue - 2 - i * 1.5, vValue + 2 + i * 1.5);
    oLine.AddXY(i, vValue);
  end;
end;
```

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `Decimation: TsgcChartDecimation` | [TsgcChartDecimation](../types/TsgcChartDecimation.md) | `__property TsgcChartDecimation Decimation;` | Default `dmNone`. |
| `FillOpacity: Double` | `Double` | `__property double FillOpacity;` | Opacity of the band fill, 0 to 1. Default 0.35. |
| `LineWidth: Double` | `Double` | `__property double LineWidth;` | Inherited. Width and dash pattern of the high and low lines. Set **LineWidth** to 0 to show the fill only. |
| `Dash: TsgcChartDashStyle` | [TsgcChartDashStyle](../types/TsgcChartDashStyle.md) | `__property TsgcChartDashStyle Dash;` | Inherited. Width and dash pattern of the high and low lines. Set **LineWidth** to 0 to show the fill only. |
| `Markers: TsgcChartSeriesMarkers` | [TsgcChartSeriesMarkers](../types/TsgcChartSeriesMarkers.md) | `__property TsgcChartSeriesMarkers * Markers;` | Inherited. Hidden by default. When visible, a marker is drawn on every high and every low value. |
| `Smooth: Boolean` | `Boolean` | `__property bool Smooth;` | Inherited. Default False. True draws both edges, and the fill, as a monotone cubic curve with no overshoot. |
| `ErrorBars: TsgcChartErrorBars` | [TsgcChartErrorBars](../types/TsgcChartErrorBars.md) | `__property TsgcChartErrorBars * ErrorBars;` |  |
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
procedure AddRange(const aX, aLow, aHigh: Double);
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
void __fastcall AddRange(const double aX, const double aLow, const double aHigh);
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
| `AddRange` | Appends one point with its low and high values and calls **Changed**. |

## Method details

### AddRange

Appends one point with its low and high values and calls **Changed**.

```pascal
procedure AddRange(const aX, aLow, aHigh: Double);
```

```cpp
void __fastcall AddRange(const double aX, const double aLow, const double aHigh);
```

