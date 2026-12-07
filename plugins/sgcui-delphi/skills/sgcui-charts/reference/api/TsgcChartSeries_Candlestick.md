# TsgcChartSeries_Candlestick

unit: sgcCharts_Series

Add `sgcCharts_Series` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcCharts_Series

These two series descend from **TsgcChartSeries_OHLCBase**, the common base of every open/high/low/close series. TsgcChartSeries_OHLCBase owns an OHLC buffer instead of the X/Y buffer the line-family series use, and implements the methods that feed it; **TsgcChartSeries_Candlestick** draws each bar as a filled or hollow candle body with wicks, and **TsgcChartSeries_OHLC** draws each bar as a vertical line with open and close ticks.

### TsgcChartSeries_OHLCBase

| Property | Type | Description |
| --- | --- | --- |
| OHLCBuffer | TsgcChartOHLCBuffer (read-only) | The underlying ring buffer of candles. See TsgcChartBuffer and TsgcChartOHLCBuffer. |
| Capacity | Integer | Maximum number of candles the buffer holds. Default 100000. |
| BufferMode | TsgcChartBufferMode | `cbmOverwrite` (default) drops the oldest candle once the buffer is full; `cbmGrow` doubles the capacity instead. |
| UpColor | TsgcUIColor | Colour used when a candle's close is greater than or equal to its open. Default a green, $FF1BAF7A. |
| DownColor | TsgcUIColor | Colour used when a candle's close is below its open. Default a red, $FFE34948. |

### TsgcChartSeries_Candlestick

**TsgcChartSeries_Candlestick** draws each candle as a body between open and close, coloured with **UpColor** or **DownColor**, plus a wick from the high to the low.

| Property | Type | Description |
| --- | --- | --- |
| WickColor | TsgcUIColor | Default 0, meaning the wick takes the colour of the candle body. A non-zero value overrides it for every candle. |
| BodyWidthPercent | Integer | Share of the candle slot covered by the body, 1..100. Default 70. |
| HollowUp | Boolean | Default False. True draws up candles (close >= open) as an outline in **UpColor** instead of a filled body. |

### TsgcChartSeries_OHLC

**TsgcChartSeries_OHLC** draws each bar as a vertical line from the high to the low, with a short tick to the left at the open and a short tick to the right at the close, coloured with **UpColor** or **DownColor**.

| Property | Type | Description |
| --- | --- | --- |
| TickWidthPercent | Integer | Share of the candle slot covered by the open and close ticks, 1..100. Default 70. |
| LineWidth | Double | Device pixels at scale 1. Default 1. |

### Example: A candlestick series and an OHLC series

```pascal
uses
  SysUtils,
  sgcCharts_Chart, sgcCharts_Series, sgcCharts_Axis, sgcCharts_Types,
  sgcUICore_Canvas, sgcUICore_Canvas_Raster;

var
  vChart: TsgcChart;
  vCandle: TsgcChartSeries_Candlestick;
  vOHLC: TsgcChartSeries_OHLC;
  vRaster: TsgcUICanvas_Raster;
  i: Integer;
  vOpen, vClose: Double;
begin
  vChart := TsgcChart.Create(nil);
  try
    vChart.Axes.Add.Name := 'x';
    vChart.Axes[0].Position := capBottom;
    vChart.Axes.Add.Name := 'y';
    vChart.Axes[1].Position := capLeft;

    vCandle := TsgcChartSeries_Candlestick.Create(nil);
    vOHLC := TsgcChartSeries_OHLC.Create(nil);
    try
      vCandle.Chart := vChart;
      vCandle.AxisX := 'x';
      vCandle.AxisY := 'y';
      vCandle.WickColor := $FF000000;
      vCandle.BodyWidthPercent := 60;
      vCandle.HollowUp := True;

      for i := 0 to 18 do
      begin
        vOpen := 100 + i;
        vClose := vOpen + (i mod 3) - 1;
        vCandle.AddOHLC(i, vOpen, vOpen + 3, vClose - 3, vClose);
      end;
      vCandle.UpdateLastOHLC(18, 118, 125, 110, 121);

      vOHLC.Chart := vChart;
      vOHLC.AxisX := 'x';
      vOHLC.AxisY := 'y';
      vOHLC.TickWidthPercent := 50;
      vOHLC.LineWidth := 2;
      for i := 0 to 18 do
        vOHLC.AddOHLC(i, 90 - i, 95 - i, 80 - i, 85 - i);

      Writeln('candlestick index: ', vCandle.Index);
      Writeln('ohlc index: ', vOHLC.Index);

      vRaster := TsgcUICanvas_Raster.Create(600, 300);
      try
        vChart.Render(vRaster, sgcUIRect(0, 0, 600, 300));
        vRaster.SaveToPNGFile('candles.png');
      finally
        vRaster.Free;
      end;
    finally
      vCandle.Free;
      vOHLC.Free;
    end;
  finally
    vChart.Free;
  end;
end.
```

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `WickColor: TsgcUIColor` | `TsgcUIColor` | `__property TsgcUIColor WickColor;` | Default 0, meaning the wick takes the colour of the candle body. A non-zero value overrides it for every candle. |
| `BodyWidthPercent: Integer` | `Integer` | `__property int BodyWidthPercent;` | Share of the candle slot covered by the body, 1..100. Default 70. |
| `HollowUp: Boolean` | `Boolean` | `__property bool HollowUp;` | Default False. True draws up candles (close >= open) as an outline in **UpColor** instead of a filled body. |
| `OHLCBuffer: TsgcChartOHLCBuffer (read-only)` | [TsgcChartOHLCBuffer](../types/TsgcChartOHLCBuffer.md) | `__property TsgcChartOHLCBuffer * OHLCBuffer /* read-only */;` |  |
| `Capacity: Integer` | `Integer` | `__property int Capacity;` |  |
| `BufferMode: TsgcChartBufferMode` | [TsgcChartBufferMode](../types/TsgcChartBufferMode.md) | `__property TsgcChartBufferMode BufferMode;` |  |
| `UpColor: TsgcUIColor` | `TsgcUIColor` | `__property TsgcUIColor UpColor;` |  |
| `DownColor: TsgcUIColor` | `TsgcUIColor` | `__property TsgcUIColor DownColor;` |  |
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
procedure AddOHLC(const aX, aOpen, aHigh, aLow, aClose: Double; const aVolume: Double = 0);
procedure UpdateLastOHLC(const aX, aOpen, aHigh, aLow, aClose: Double; const aVolume: Double = 0);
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
void __fastcall AddOHLC(const double aX, const double aOpen, const double aHigh, const double aLow, const double aClose, const double aVolume = 0);
void __fastcall UpdateLastOHLC(const double aX, const double aOpen, const double aHigh, const double aLow, const double aClose, const double aVolume = 0);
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
| `AddOHLC` | Appends one candle and calls **Changed**. |
| `UpdateLastOHLC` | Replaces the newest candle when its X equals **aX**, otherwise appends a new one, and calls **Changed**. Meant for a live feed that keeps updating the candle in progress until its period closes. |
| `Clear` | Empties the buffer and calls **Changed**. |

## Method details

### AddOHLC

Appends one candle and calls **Changed**.

```pascal
procedure AddOHLC(const aX, aOpen, aHigh, aLow, aClose: Double; const aVolume: Double = 0);
```

```cpp
void __fastcall AddOHLC(const double aX, const double aOpen, const double aHigh, const double aLow, const double aClose, const double aVolume = 0);
```

### UpdateLastOHLC

Replaces the newest candle when its X equals **aX**, otherwise appends a new one, and calls **Changed**. Meant for a live feed that keeps updating the candle in progress until its period closes.

```pascal
procedure UpdateLastOHLC(const aX, aOpen, aHigh, aLow, aClose: Double; const aVolume: Double = 0);
```

```cpp
void __fastcall UpdateLastOHLC(const double aX, const double aOpen, const double aHigh, const double aLow, const double aClose, const double aVolume = 0);
```

### Clear

Empties the buffer and calls **Changed**.

```pascal
procedure Clear;
```

```cpp
void __fastcall Clear();
```

