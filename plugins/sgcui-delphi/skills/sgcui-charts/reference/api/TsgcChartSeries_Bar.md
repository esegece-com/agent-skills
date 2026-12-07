# TsgcChartSeries_Bar

unit: sgcCharts_Series

Add `sgcCharts_Series` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcCharts_Series

**TsgcChartSeries_Bar** descends from **TsgcChartSeries_XY** (see TsgcChartSeries_XY for **Buffer**, **AddXY**, **AddY**, **Clear**, **Capacity** and **BufferMode**) and draws one bar per point.

### Grouping and stacking

With **cbgGrouped**, the visible bar series that share the same axes, orientation and grouping are placed side by side inside each X slot. With **cbgStacked**, those series are piled instead, in series order: positive values are stacked on the positive side and negative values on the negative side, so a series with a negative value at a given X does not push the positive stack up. **cbgNone** draws every bar series on its own, overlapping the others at the same X.

### Example: Two grouped bar series

```pascal
uses
  SysUtils,
  sgcCharts_Chart, sgcCharts_Series, sgcCharts_Axis, sgcCharts_Types,
  sgcUICore_Canvas, sgcUICore_Canvas_Raster;

var
  vChart: TsgcChart;
  vBar1, vBar2: TsgcChartSeries_Bar;
  vRaster: TsgcUICanvas_Raster;
  i: Integer;
begin
  vChart := TsgcChart.Create(nil);
  try
    vChart.Axes.Add.Name := 'x';
    vChart.Axes[0].Position := capBottom;
    vChart.Axes.Add.Name := 'y';
    vChart.Axes[1].Position := capLeft;

    vBar1 := TsgcChartSeries_Bar.Create(nil);
    vBar2 := TsgcChartSeries_Bar.Create(nil);
    try
      vBar1.Chart := vChart;
      vBar1.AxisX := 'x';
      vBar1.AxisY := 'y';
      vBar1.Title := 'Budget';
      vBar1.Orientation := cboVertical;
      vBar1.Grouping := cbgGrouped;
      vBar1.BarWidthPercent := 80;

      vBar2.Chart := vChart;
      vBar2.AxisX := 'x';
      vBar2.AxisY := 'y';
      vBar2.Title := 'Actual';
      vBar2.Orientation := cboVertical;
      vBar2.Grouping := cbgGrouped;
      vBar2.BarWidthPercent := 80;

      for i := 0 to 5 do
      begin
        vBar1.AddXY(i, 40 + i * 5);
        vBar2.AddXY(i, 35 + i * 6);
      end;

      Writeln('bar1 orientation: ', Ord(vBar1.Orientation));
      Writeln('bar grouping: ', Ord(vBar1.Grouping));

      vRaster := TsgcUICanvas_Raster.Create(600, 300);
      try
        vChart.Render(vRaster, sgcUIRect(0, 0, 600, 300));
        vRaster.SaveToPNGFile('bars.png');
      finally
        vRaster.Free;
      end;
    finally
      vBar1.Free;
      vBar2.Free;
    end;
  finally
    vChart.Free;
  end;
end.
```

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `Decimation: TsgcChartDecimation` | [TsgcChartDecimation](../types/TsgcChartDecimation.md) | `__property TsgcChartDecimation Decimation;` | Default `dmNone` for a bar series, unlike the `dmMinMax` default on the base TsgcChartSeries: bars are meant to be shown one per pixel column or wider, not decimated away. See Decimation. |
| `Orientation: TsgcChartBarOrientation` | [TsgcChartBarOrientation](../types/TsgcChartBarOrientation.md) | `__property TsgcChartBarOrientation Orientation;` | `cboVertical` (default) or `cboHorizontal`. A horizontal bar series maps its X (position) to the vertical axis and its Y (value) to the horizontal axis, so the bars grow sideways instead of upward. |
| `BarWidthPercent: Integer` | `Integer` | `__property int BarWidthPercent;` | Share of the X slot covered by the bar, or by the bar group, 1..100. Default 70. |
| `Grouping: TsgcChartBarGrouping` | [TsgcChartBarGrouping](../types/TsgcChartBarGrouping.md) | `__property TsgcChartBarGrouping Grouping;` | `cbgNone` (default), `cbgGrouped` or `cbgStacked`. See below. |
| `ErrorBars: TsgcChartErrorBars` | [TsgcChartErrorBars](../types/TsgcChartErrorBars.md) | `__property TsgcChartErrorBars * ErrorBars;` | Hidden by default. An error bar with end caps on every bar, drawn from the top of the stack on a stacked bar: fixed, percent, standard deviation or custom values. See Error Bars. |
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
procedure Draw(aCanvas: TsgcUICanvas; aXAxis, aYAxis: TsgcChartAxis; const aPlot: TsgcUIRect; aScale: Double);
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
procedure DrawLegendSymbol(aCanvas: TsgcUICanvas; const aRect: TsgcUIRect; aScale: Double);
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
void __fastcall DrawLegendSymbol(TsgcUICanvas * aCanvas, const TsgcUIRect &aRect, double aScale);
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

