# TsgcChartSeries_Volume

unit: sgcCharts_Series_Financial

Add `sgcCharts_Series_Financial` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcCharts_Series_Financial

**Registered and Trial editions only** (excluded from the Community edition; see Editions).

**TsgcChartSeries_Volume** draws the volume bars of an OHLC **Source**, coloured by whether that bar closed up or down. It descends directly from TsgcChartSeries_Indicator (not from TsgcChartSeries_Oscillator): volume has no fixed ceiling, so it keeps a floating Y range with its baseline pinned at zero instead of a 0..100 scale. It computes two outputs per bar, 0 is the volume and 1 is the direction (1 for close >= open, 0 otherwise), but only output 0 counts towards the Y extents, so the direction flag never stretches the axis. Like RSI, Stochastic, MACD and ATR it is normally placed in its own pane below the price, since its scale does not match price. See Synchronizing with the source for how it keeps its outputs in line with **Source**, the same rules apply here.

### Example: Volume bars under a candlestick series

```pascal
uses
  SysUtils, Math,
  sgcCharts_Chart, sgcCharts_Series, sgcCharts_Series_Financial,
  sgcCharts_Axis, sgcCharts_Types, sgcUICore_Canvas, sgcUICore_Canvas_Raster;

var
  vChart: TsgcChart;
  vAxisX, vAxisY: TsgcChartAxis;
  vPrice: TsgcChartSeries_Candlestick;
  vVolume: TsgcChartSeries_Volume;
  vRaster: TsgcUICanvas_Raster;
  i: Integer;
  vClose, vOpen, vVol: Double;
begin
  vChart := TsgcChart.Create(nil);
  try
    vAxisX := vChart.Axes.Add;
    vAxisX.Name := 'bottom';
    vAxisX.Position := capBottom;
    vAxisY := vChart.Axes.Add;
    vAxisY.Name := 'left';
    vAxisY.Position := capLeft;

    vPrice := TsgcChartSeries_Candlestick.Create(nil);
    vVolume := TsgcChartSeries_Volume.Create(nil);
    try
      vPrice.Chart := vChart;
      vPrice.AxisX := 'bottom';
      vPrice.AxisY := 'left';

      vClose := 100;
      for i := 0 to 79 do
      begin
        vOpen := vClose;
        vClose := vOpen + Sin(i / 6) * 2 + (Random - 0.5);
        vVol := 1000 + Random(500);
        vPrice.AddOHLC(i, vOpen, Max(vOpen, vClose) + 1,
          Min(vOpen, vClose) - 1, vClose, vVol);
      end;

      vVolume.Chart := vChart;
      vVolume.AxisX := 'bottom';
      vVolume.AxisY := 'left';
      vVolume.Source := vPrice;
      vVolume.BarWidthPercent := 70;

      vVolume.Sync;
      Writeln('last volume: ',
        vVolume.Values[0, vVolume.PointCount - 1]: 0: 2);
      Writeln('last bar up: ',
        vVolume.Values[1, vVolume.PointCount - 1] <> 0);

      vRaster := TsgcUICanvas_Raster.Create(800, 400);
      try
        vChart.Render(vRaster, sgcUIRect(0, 0, 800, 400));
        vRaster.SaveToPNGFile('volume.png');
      finally
        vRaster.Free;
      end;
    finally
      vVolume.Free;
      vPrice.Free;
    end;
  finally
    vChart.Free;
  end;
end;
```

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `UpColor: TsgcUIColor` | `TsgcUIColor` | `__property TsgcUIColor UpColor;` | Colour of a bar whose close is greater than or equal to its open. Defaults to the chart's up colour with reduced opacity. |
| `DownColor: TsgcUIColor` | `TsgcUIColor` | `__property TsgcUIColor DownColor;` | Colour of a bar whose close is below its open. Defaults to the chart's down colour with reduced opacity. |
| `BarWidthPercent: Integer` | `Integer` | `__property int BarWidthPercent;` | Share of the X slot covered by a bar, 1 to 100. Default 70. |
| `OutputCount: Integer (read-only)` | `Integer` | `__property int OutputCount /* read-only */;` |  |
| `PointCount: Integer (read-only)` | `Integer` | `__property int PointCount /* read-only */;` |  |
| `XValues[aIndex: Integer]: Double (read-only)` | `Double` | `__property double XValues[aIndex: Integer] /* read-only */;` |  |
| `Values[aLine, aIndex: Integer]: Double (read-only)` | `Double` | `__property double Values[aLine, aIndex: Integer] /* read-only */;` |  |
| `Source: TsgcChartSeries` | [TsgcChartSeries](../types/TsgcChartSeries.md) | `__property TsgcChartSeries * Source;` |  |
| `LineWidth: Double` | `Double` | `__property double LineWidth;` |  |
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
procedure Sync;
procedure Recalculate;
function GetDataRange(var aXMin, aXMax, aYMin, aYMax: Double): Boolean;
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
void __fastcall Sync();
void __fastcall Recalculate();
bool __fastcall GetDataRange(double &aXMin, double &aXMax, double &aYMin, double &aYMax);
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
| `Draw` | Overridden to paint volume bars, up bars in **UpColor** and down bars in **DownColor**, instead of the line TsgcChartSeries_Indicator draws by default. |
| `DrawLegendSymbol` | Overridden to match the bar legend symbol instead of the line symbol. |

## Method details

### Draw

Overridden to paint volume bars, up bars in **UpColor** and down bars in **DownColor**, instead of the line TsgcChartSeries_Indicator draws by default.

```pascal
procedure Draw(aCanvas: TsgcUICanvas; aXAxis, aYAxis: TsgcChartAxis; const aPlot: TsgcUIRect; aScale: Double);
```

```cpp
void __fastcall Draw(TsgcUICanvas * aCanvas, TsgcChartAxis * aXAxis, TsgcChartAxis * aYAxis, const TsgcUIRect &aPlot, double aScale);
```

### DrawLegendSymbol

Overridden to match the bar legend symbol instead of the line symbol.

```pascal
procedure DrawLegendSymbol(aCanvas: TsgcUICanvas; const aRect: TsgcUIRect; aScale: Double);
```

```cpp
void __fastcall DrawLegendSymbol(TsgcUICanvas * aCanvas, const TsgcUIRect &aRect, double aScale);
```

