# TsgcChartSeries_Area

unit: sgcCharts_Series

Add `sgcCharts_Series` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcCharts_Series

**TsgcChartSeries_Area** descends from TsgcChartSeries_Line, so it draws the same polyline (with **LineWidth**, **Dash** and **Markers**) and additionally fills the area between that line and a baseline value.

A point whose Y is NaN is a gap: the line and the fill both stop at the previous point and start again at the next one. See Gaps.

### Example: An area series with a raised baseline and a gradient fill

```pascal
uses
  SysUtils, Math,
  sgcCharts_Chart, sgcCharts_Series, sgcCharts_Axis, sgcCharts_Types,
  sgcUICore_Canvas, sgcUICore_Canvas_Raster;

var
  vChart: TsgcChart;
  vArea: TsgcChartSeries_Area;
  vRaster: TsgcUICanvas_Raster;
  i: Integer;
begin
  vChart := TsgcChart.Create(nil);
  try
    vChart.Axes.Add.Name := 'x';
    vChart.Axes[0].Position := capBottom;
    vChart.Axes.Add.Name := 'y';
    vChart.Axes[1].Position := capLeft;

    vArea := TsgcChartSeries_Area.Create(nil);
    try
      vArea.Chart := vChart;
      vArea.AxisX := 'x';
      vArea.AxisY := 'y';
      vArea.Baseline := 10;
      vArea.FillOpacity := 0.5;
      vArea.Gradient := True;

      for i := 0 to 59 do
        vArea.AddXY(i, Sin(i / 8) * 25 + 40);

      Writeln('baseline: ', vArea.Baseline: 0: 1);
      Writeln('fill opacity: ', vArea.FillOpacity: 0: 2);

      vRaster := TsgcUICanvas_Raster.Create(600, 300);
      try
        vChart.Render(vRaster, sgcUIRect(0, 0, 600, 300));
        vRaster.SaveToPNGFile('area.png');
      finally
        vRaster.Free;
      end;
    finally
      vArea.Free;
    end;
  finally
    vChart.Free;
  end;
end.
```

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `Baseline: Double` | `Double` | `__property double Baseline;` | The fill goes from the line down (or up, when the line is below it) to this value. Default 0. |
| `FillOpacity: Double` | `Double` | `__property double FillOpacity;` | 0..1. Default 0.35. |
| `Gradient: Boolean` | `Boolean` | `__property bool Gradient;` | False (default) fills with a flat colour at **FillOpacity**. True fills with a vertical gradient that goes from the fill colour at **FillOpacity** down to fully transparent at **Baseline**. |
| `LineWidth: Double` | `Double` | `__property double LineWidth;` |  |
| `Dash: TsgcChartDashStyle` | [TsgcChartDashStyle](../types/TsgcChartDashStyle.md) | `__property TsgcChartDashStyle Dash;` |  |
| `Markers: TsgcChartSeriesMarkers` | [TsgcChartSeriesMarkers](../types/TsgcChartSeriesMarkers.md) | `__property TsgcChartSeriesMarkers * Markers;` |  |
| `Smooth: Boolean` | `Boolean` | `__property bool Smooth;` | Inherited from TsgcChartSeries_Line. **Smooth** draws the outline and the fill as a monotone cubic curve with no overshoot. **ErrorBars** draws a vertical error bar on every point; see Error Bars. |
| `ErrorBars: TsgcChartErrorBars` | [TsgcChartErrorBars](../types/TsgcChartErrorBars.md) | `__property TsgcChartErrorBars * ErrorBars;` | Inherited from TsgcChartSeries_Line. **Smooth** draws the outline and the fill as a monotone cubic curve with no overshoot. **ErrorBars** draws a vertical error bar on every point; see Error Bars. |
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
| `Decimation: TsgcChartDecimation` | [TsgcChartDecimation](../types/TsgcChartDecimation.md) | `__property TsgcChartDecimation Decimation;` |  |
| `LastValueMarker: TsgcChartLastValueMarker` | [TsgcChartLastValueMarker](../types/TsgcChartLastValueMarker.md) | `__property TsgcChartLastValueMarker * LastValueMarker;` |  |
| `BidAskBand: TsgcChartBidAskBand` | [TsgcChartBidAskBand](../types/TsgcChartBidAskBand.md) | `__property TsgcChartBidAskBand * BidAskBand;` |  |

## Methods

Delphi

```pascal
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

