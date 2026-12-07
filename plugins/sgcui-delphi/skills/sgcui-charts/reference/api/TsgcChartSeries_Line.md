# TsgcChartSeries_Line

unit: sgcCharts_Series

Add `sgcCharts_Series` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcCharts_Series

These three series descend from **TsgcChartSeries_XY**, the common base of every X/Y series (line, fast line, step line, area, bar and scatter, see TsgcChartSeries for the properties every series shares). TsgcChartSeries_XY owns the point buffer and the methods that feed it; **TsgcChartSeries_Line** draws a polyline with an optional dash pattern and point markers; **TsgcChartSeries_FastLine** is a thinner variant meant for large live data; **TsgcChartSeries_StepLine** descends from TsgcChartSeries_Line and draws a stepped line instead of straight segments.

### TsgcChartSeries_XY

**TsgcChartSeries_XY** owns a **Buffer** of X/Y points and implements the data methods every line, area, step line, bar and scatter series shares. It is not abstract, but it is normally used through one of its descendants rather than on its own.

| Property | Type | Description |
| --- | --- | --- |
| Buffer | TsgcChartBuffer (read-only) | The underlying ring buffer. See TsgcChartBuffer and TsgcChartOHLCBuffer. |
| Capacity | Integer | Maximum number of points the buffer holds. Default 100000. |
| BufferMode | TsgcChartBufferMode | `cbmOverwrite` (default) drops the oldest point once the buffer is full; `cbmGrow` doubles the capacity instead. |

### TsgcChartSeries_Line

**TsgcChartSeries_Line** draws the points of the buffer as a polyline, with an optional dash pattern and optional point markers.

| Property | Type | Description |
| --- | --- | --- |
| LineWidth | Double | Device pixels at scale 1. Default 2. |
| Dash | TsgcChartDashStyle | `cdsSolid`, `cdsDash`, `cdsDot` or `cdsDashDot`. Default `cdsSolid`. |
| Markers | TsgcChartSeriesMarkers | Hidden by default (**Visible** is False). See TsgcChartSeriesMarkers below. |
| Smooth | Boolean | Default False. True draws a monotone cubic curve through the points (Fritsch-Carlson) instead of straight segments. The curve passes through every point and never overshoots: between two points it stays inside their Y range, so a smoothed series shows no false peak or dip. When the pixel X of the visible points are not strictly increasing or decreasing, the series falls back to straight segments. TsgcChartSeries_Area and TsgcChartSeries_RangeArea inherit it. TsgcChartSeries_StepLine ignores it. |
| ErrorBars | TsgcChartErrorBars | Hidden by default. A vertical error bar with end caps on every point: fixed, percent, standard deviation or custom values. See Error Bars. |

### TsgcChartSeries_FastLine

**TsgcChartSeries_FastLine** is a thin line meant for large live data: it has no markers and no dash pattern, and its segments join with a bevel join rather than the round join TsgcChartSeries_Line uses, which keeps it cheap to redraw at a high update rate.

| Property | Type | Description |
| --- | --- | --- |
| LineWidth | Double | Device pixels at scale 1. Default 1. |

### TsgcChartSeries_StepLine

**TsgcChartSeries_StepLine** descends from TsgcChartSeries_Line, so it also has **LineWidth**, **Dash** and **Markers**, but it connects consecutive points with a horizontal and a vertical segment instead of a straight diagonal one.

| Property | Type | Description |
| --- | --- | --- |
| StepMode | TsgcChartStepMode | `csmBefore`, `csmAfter` or `csmCenter`. Default `csmAfter`. |

With **csmAfter**, a value holds until the next point is reached, so the step happens right at each point. With **csmBefore**, the value is reached at the previous point, so the step happens just before it. With **csmCenter**, the step happens half way between the two points.

**Note:** TsgcChartSeries_StepLine inherits **Smooth** from TsgcChartSeries_Line but ignores it. A stepped line is always drawn with horizontal and vertical segments.

### TsgcChartSeriesMarkers

**TsgcChartSeriesMarkers** is the small persistent object exposed by the **Markers** property of TsgcChartSeries_Line and of TsgcChartSeries_Scatter. It draws one shape centred on every visible point.

| Property | Type | Description |
| --- | --- | --- |
| Visible | Boolean | Whether markers are drawn. The default depends on the owning series: False for TsgcChartSeries_Line and its descendants, True for TsgcChartSeries_Scatter. |
| Shape | TsgcChartMarkerShape | `cmsSquare`, `cmsCircle`, `cmsTriangle` or `cmsDiamond`. Default `cmsCircle`. |
| Size | Integer | Diameter in device pixels at scale 1. Default 6. |

### Gaps

A point whose Y is **NaN** is a gap. The line stops at the previous point and starts again at the next one, so missing samples from a data logger or a model show as a break instead of a straight segment across them. Add a gap with `AddXY(X, NaN)`, with `AddY(NaN)` or by appending NaN to the **Buffer**.

- TsgcChartSeries_Line, TsgcChartSeries_FastLine and TsgcChartSeries_StepLine break the line at every gap. TsgcChartSeries_Area also breaks its fill.
- With **Smooth**, the curve is calculated separately for each block of points between two gaps.
- Gaps are ignored when the automatic axis range is calculated. No marker or error bar is drawn on a gap, and the crosshair and tooltips show no value inside it.
- A single point between two gaps has no line to draw, so it is only visible when **Markers** are shown.
- Consecutive NaN values make one gap. Decimation keeps the gaps, so a break stays visible at any zoom level.

Data without NaN values is drawn exactly as before.

```pascal
uses
  Math, sgcCharts_Series;

procedure AddLoggerData(aSeries: TsgcChartSeries_Line);
begin
  aSeries.AddXY(0, 10.5);
  aSeries.AddXY(1, 12.0);
  aSeries.AddXY(2, NaN); // missing sample: the line breaks here
  aSeries.AddXY(3, 11.2);
  aSeries.AddXY(4, 13.8);
end;
```

### Example: Line, fast line and step line series on one chart

```pascal
uses
  SysUtils, Math,
  sgcCharts_Chart, sgcCharts_Series, sgcCharts_Axis, sgcCharts_Types,
  sgcUICore_Canvas, sgcUICore_Canvas_Raster;

var
  vChart: TsgcChart;
  vLine: TsgcChartSeries_Line;
  vFast: TsgcChartSeries_FastLine;
  vStep: TsgcChartSeries_StepLine;
  vRaster: TsgcUICanvas_Raster;
  i: Integer;
begin
  vChart := TsgcChart.Create(nil);
  try
    vChart.Axes.Add.Name := 'x';
    vChart.Axes[0].Position := capBottom;
    vChart.Axes.Add.Name := 'y';
    vChart.Axes[1].Position := capLeft;

    vLine := TsgcChartSeries_Line.Create(nil);
    vFast := TsgcChartSeries_FastLine.Create(nil);
    vStep := TsgcChartSeries_StepLine.Create(nil);
    try
      vLine.Chart := vChart;
      vLine.AxisX := 'x';
      vLine.AxisY := 'y';
      vLine.Dash := cdsDash;
      vLine.Markers.Visible := True;
      vLine.Markers.Shape := cmsDiamond;
      for i := 0 to 29 do
        vLine.AddXY(i, Sin(i / 5) * 40 + 60);

      vFast.Chart := vChart;
      vFast.AxisX := 'x';
      vFast.AxisY := 'y';
      vFast.LineWidth := 3;
      for i := 0 to 29 do
        vFast.AddXY(i, Cos(i / 5) * 20 + 20);

      vStep.Chart := vChart;
      vStep.AxisX := 'x';
      vStep.AxisY := 'y';
      vStep.StepMode := csmCenter;
      for i := 0 to 9 do
        vStep.AddXY(i * 3, (i mod 2) * 30);

      Writeln('line dash: ', Ord(vLine.Dash));
      Writeln('step mode: ', Ord(vStep.StepMode));

      vRaster := TsgcUICanvas_Raster.Create(600, 300);
      try
        vChart.Render(vRaster, sgcUIRect(0, 0, 600, 300));
        vRaster.SaveToPNGFile('line.png');
      finally
        vRaster.Free;
      end;
    finally
      vLine.Free;
      vFast.Free;
      vStep.Free;
    end;
  finally
    vChart.Free;
  end;
end.
```

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `LineWidth: Double` | `Double` | `__property double LineWidth;` | Device pixels at scale 1. Default 2. |
| `Dash: TsgcChartDashStyle` | [TsgcChartDashStyle](../types/TsgcChartDashStyle.md) | `__property TsgcChartDashStyle Dash;` | `cdsSolid`, `cdsDash`, `cdsDot` or `cdsDashDot`. Default `cdsSolid`. |
| `Markers: TsgcChartSeriesMarkers` | [TsgcChartSeriesMarkers](../types/TsgcChartSeriesMarkers.md) | `__property TsgcChartSeriesMarkers * Markers;` | Hidden by default (**Visible** is False). See TsgcChartSeriesMarkers below. |
| `Smooth: Boolean` | `Boolean` | `__property bool Smooth;` | Default False. True draws a monotone cubic curve through the points (Fritsch-Carlson) instead of straight segments. The curve passes through every point and never overshoots: between two points it stays inside their Y range, so a smoothed series shows no false peak or dip. When the pixel X of the visible points are not strictly increasing or decreasing, the series falls back to straight segments. TsgcChartSeries_Area and TsgcChartSeries_RangeArea inherit it. TsgcChartSeries_StepLine ignores it. |
| `ErrorBars: TsgcChartErrorBars` | [TsgcChartErrorBars](../types/TsgcChartErrorBars.md) | `__property TsgcChartErrorBars * ErrorBars;` | Hidden by default. A vertical error bar with end caps on every point: fixed, percent, standard deviation or custom values. See Error Bars. |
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

| Methods | Description |
| --- | --- |
| `AddXY` | Appends one point and calls **Changed**. A NaN **aY** adds a gap, see Gaps. |
| `AddY` | Appends one point at X equal to the newest point's X plus 1 (0 for an empty buffer) and calls **Changed**. Useful when X is a running index rather than a real coordinate. A NaN **aY** adds a gap, see Gaps. |
| `Clear` | Empties the buffer and calls **Changed**. |

## Method details

### AddXY

Appends one point and calls **Changed**. A NaN **aY** adds a gap, see Gaps.

```pascal
procedure AddXY(const aX, aY: Double);
```

```cpp
void __fastcall AddXY(const double aX, const double aY);
```

### AddY

Appends one point at X equal to the newest point's X plus 1 (0 for an empty buffer) and calls **Changed**. Useful when X is a running index rather than a real coordinate. A NaN **aY** adds a gap, see Gaps.

```pascal
procedure AddY(const aY: Double);
```

```cpp
void __fastcall AddY(const double aY);
```

### Clear

Empties the buffer and calls **Changed**.

```pascal
procedure Clear;
```

```cpp
void __fastcall Clear();
```

