# TsgcChartSeries

kind: class
unit: sgcCharts_Chart

## Overview

**Unit:** sgcCharts_Chart

**TsgcChartSeries** is the abstract base of every series: a `TComponent` descendant that a TsgcChart shows through its **Chart** property. It defines the colour, visibility, legend and axis-binding properties every series shares, and two abstract members, **GetDataRange** and **Draw**, that a concrete type implements. The concrete series types (line, area, step line, bar, scatter, candlestick, OHLC and the rest) are components in their own right, declared in `sgcCharts_Series` and documented separately.

### Binding to the chart and axes

A series is not owned by its chart: setting **Chart** only registers it, so the application still owns and frees the series instance (or gives it an owner in the usual Delphi way). **AxisX** and **AxisY** bind the series to one of the axes in **Chart.Axes** by **Name** (case insensitive); an empty name falls back to the first bottom axis for X and the first left axis for Y, so a chart with one axis of each does not need every series to name them.

### Colour and the palette

Leaving **Color** at 0 makes the series take the chart **Palette** colour that matches its **Index**, cycling through all 8 palette colours. Setting **Color** to a non-zero value overrides the palette for that one series. See Themes and Palette.

### Decimation

**Decimation** controls how a concrete series reduces a large buffer to roughly one set of points per pixel column before drawing. See Decimation for what each mode keeps.

### Plot area hooks

Every hook defaults to the XY behaviour, so a series that overrides only **GetDataRange** and **Draw** stays an XY series. The pie, radar, funnel and treemap series override **PlotMode**, **DrawArea** and **HitTestArea**; the heatmap stays an XY series and overrides **HitTestPoint** and **GetDataCategories**. See Plot Areas for how a mode is chosen.

### Example: A line series bound to named axes

```pascal
uses
  SysUtils, Math,
  sgcCharts_Chart, sgcCharts_Series, sgcCharts_Axis, sgcCharts_Types,
  sgcUICore_Canvas, sgcUICore_Canvas_Raster;

var
  vChart: TsgcChart;
  vSeries: TsgcChartSeries_Line;
  vBottom, vLeft: TsgcChartAxis;
  i: Integer;
  vRaster: TsgcUICanvas_Raster;
begin
  vChart := TsgcChart.Create(nil);
  try
    // ... keep the axes Axes.Add returns: Axes[0] and Axes[1] are the
    // default X and Y axes, not the new ones; no series uses the defaults
    // here, so they are hidden
    vChart.Axes.Find('X').Visible := False;
    vChart.Axes.Find('Y').Visible := False;
    vBottom := vChart.Axes.Add;
    vBottom.Name := 'bottom';
    vBottom.Position := capBottom;
    vLeft := vChart.Axes.Add;
    vLeft.Name := 'left';
    vLeft.Position := capLeft;

    vSeries := TsgcChartSeries_Line.Create(nil);
    try
      vSeries.Chart := vChart;
      vSeries.Title := 'Signal';
      vSeries.AxisX := 'bottom';
      vSeries.AxisY := 'left';
      for i := 0 to 199 do
        vSeries.AddXY(i, Sin(i / 15) * 50 + 50);

      Writeln('series index: ', vSeries.Index);
      Writeln('effective colour: $', IntToHex(vSeries.EffectiveColor, 8));

      vRaster := TsgcUICanvas_Raster.Create(600, 300);
      try
        vChart.Render(vRaster, sgcUIRect(0, 0, 600, 300));
        vRaster.SaveToPNGFile('series.png');
      finally
        vRaster.Free;
      end;
    finally
      vSeries.Free;
    end;
  finally
    vChart.Free;
  end;
end;
```

## Properties

| Delphi | Type | Description |
| --- | --- | --- |
| `FormatSettings: TFormatSettings (read-only)` | `TFormatSettings` |  |
| `DataSourceCount: Integer (read-only)` | `Integer` |  |
| `DataSources[Index: Integer]: TComponent (read-only)` | `TComponent` |  |
| `Index: Integer` | `Integer` | Position of the series in the chart's series list, -1 when not bound to a chart. |
| `Chart: TsgcChart` | [TsgcChart](./TsgcChart.md) | The chart that shows this series. Assigning it registers the series with the chart; clearing it, or setting it to a different chart, unregisters it from the previous one first. |
| `Title: string` | `string` | Text shown in the legend. See **LegendText**. |
| `Color: TsgcUIColor` | `TsgcUIColor` | 0 (the default) means an automatic palette colour. See **EffectiveColor**. |
| `Visible: Boolean` | `Boolean` | Default True. |
| `ShowInLegend: Boolean` | `Boolean` | Default True. |
| `AxisX: string` | `string` | The **Name** of the axis this series is plotted against. See Axes. |
| `AxisY: string` | `string` | The **Name** of the axis this series is plotted against. See Axes. |
| `Decimation: TsgcChartDecimation` | [TsgcChartDecimation](./TsgcChartDecimation.md) | `dmNone`, `dmMinMax` or `dmLTTB`. Default `dmMinMax`. See Decimation. |
| `LastValueMarker: TsgcChartLastValueMarker` | [TsgcChartLastValueMarker](./TsgcChartLastValueMarker.md) |  |
| `BidAskBand: TsgcChartBidAskBand` | [TsgcChartBidAskBand](./TsgcChartBidAskBand.md) |  |

## Methods

```pascal
procedure RegisterDataSource(aSource: TComponent);
procedure UnregisterDataSource(aSource: TComponent);
procedure Changed;
function EffectiveColor: TsgcUIColor;
function XAxis: TsgcChartAxis;
function YAxis: TsgcChartAxis;
function GetDataRange(var aXMin, aXMax, aYMin, aYMax: Double): Boolean;
procedure GetPlotMargin(out aXLow, aXHigh, aYLow, aYHigh: Double);
procedure Draw(aCanvas: TsgcUICanvas; aXAxis, aYAxis: TsgcChartAxis; const aPlot: TsgcUIRect; aScale: Double);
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

| Methods | Description |
| --- | --- |
| `Changed` | Asks **Chart** to repaint (calls its **Invalidate**); a no-op when **Chart** is nil. |
| `EffectiveColor` | **Color**, or the chart palette colour at **Index** when **Color** is 0. |
| `XAxis` | The axis named by **AxisX**, resolved on **Chart**; the first bottom axis when **AxisX** is empty, nil when not found. |
| `YAxis` | The axis named by **AxisY**, resolved on **Chart**; the first left axis when **AxisY** is empty, nil when not found. |
| `GetDataRange` | The series' data extents; False when it has no data. Implemented by the concrete series type. |
| `Draw` | Abstract. Paints the series inside **aPlot**, already clipped to it; values are mapped with **aXAxis.ValueToPixel** and **aYAxis.ValueToPixel**. |
| `DrawLegendSymbol` | Paints the legend symbol. The default is a filled square of **EffectiveColor**; concrete types override it. |
| `LegendText` | **Title** when set, else the component **Name**. |
| `PlotMode` | Mode this series gives its plot area: `cpmXY` (default), `cpmPolar` or `cpmCell`. See Plot Areas. |
| `DrawArea` | Paints a polar area (called on the first radar of the area with every drawn radar in **aSeries**) or a cell (**aSeries** holds only this series). The canvas is clipped to the area. The default does nothing. |
| `HitTestArea` | Hit test of a polar area or a cell, with the arguments of **DrawArea**. The default returns False. |
| `HitTestPoint` | Hit test of an XY series the interaction does not know, such as the heatmap. The default returns False. |
| `TooltipText` | Tooltip of a hit of this series; an empty string (the default) uses the interaction format. Several lines are drawn as plain lines. |
| `AreaClick` | A click on a hit of this series, after **OnSeriesClick**. Explode (pie) and drill (treemap) run here. The default does nothing. |
| `LegendItemCount` | Legend entries of the series, 1 by default; a pie returns one per slice. |
| `MeasureLegendItem` | Size of legend entry **aItem**. The default is the symbol, a gap and **LegendText** on one line. |
| `DrawLegendItem` | Paints legend entry **aItem** inside **aRect**. The default calls **DrawLegendSymbol** and draws **LegendText**. |
| `GetDataCategories` | Run-time category texts for a category axis without **Categories**; True when **aList** was filled. The heatmap uses it for its line and cell labels. The default returns False. |

## Method details

### Changed

Asks **Chart** to repaint (calls its **Invalidate**); a no-op when **Chart** is nil.

```pascal
procedure Changed;
```

```cpp
void __fastcall Changed();
```

### EffectiveColor

**Color**, or the chart palette colour at **Index** when **Color** is 0.

```pascal
function EffectiveColor: TsgcUIColor;
```

```cpp
TsgcUIColor __fastcall EffectiveColor();
```

**Returns:** TsgcUIColor

### XAxis

The axis named by **AxisX**, resolved on **Chart**; the first bottom axis when **AxisX** is empty, nil when not found.

```pascal
function XAxis: TsgcChartAxis;
```

```cpp
TsgcChartAxis * __fastcall XAxis();
```

**Returns:** TsgcChartAxis

### YAxis

The axis named by **AxisY**, resolved on **Chart**; the first left axis when **AxisY** is empty, nil when not found.

```pascal
function YAxis: TsgcChartAxis;
```

```cpp
TsgcChartAxis * __fastcall YAxis();
```

**Returns:** TsgcChartAxis

### GetDataRange

The series' data extents; False when it has no data. Implemented by the concrete series type.

```pascal
function GetDataRange(var aXMin, aXMax, aYMin, aYMax: Double): Boolean;
```

```cpp
bool __fastcall GetDataRange(double &aXMin, double &aXMax, double &aYMin, double &aYMax);
```

**Returns:** Boolean (abstract)

### Draw

Abstract. Paints the series inside **aPlot**, already clipped to it; values are mapped with **aXAxis.ValueToPixel** and **aYAxis.ValueToPixel**.

```pascal
procedure Draw(aCanvas: TsgcUICanvas; aXAxis, aYAxis: TsgcChartAxis; const aPlot: TsgcUIRect; aScale: Double);
```

```cpp
void __fastcall Draw(TsgcUICanvas * aCanvas, TsgcChartAxis * aXAxis, TsgcChartAxis * aYAxis, const TsgcUIRect &aPlot, double aScale);
```

### DrawLegendSymbol

Paints the legend symbol. The default is a filled square of **EffectiveColor**; concrete types override it.

```pascal
procedure DrawLegendSymbol(aCanvas: TsgcUICanvas; const aRect: TsgcUIRect; aScale: Double);
```

```cpp
void __fastcall DrawLegendSymbol(TsgcUICanvas * aCanvas, const TsgcUIRect &aRect, double aScale);
```

### LegendText

**Title** when set, else the component **Name**.

```pascal
function LegendText: string;
```

```cpp
UnicodeString __fastcall LegendText();
```

**Returns:** string

### PlotMode

Mode this series gives its plot area: `cpmXY` (default), `cpmPolar` or `cpmCell`. See Plot Areas.

```pascal
function PlotMode: TsgcChartPlotMode;
```

```cpp
TsgcChartPlotMode __fastcall PlotMode();
```

**Returns:** TsgcChartPlotMode (virtual)

### DrawArea

Paints a polar area (called on the first radar of the area with every drawn radar in **aSeries**) or a cell (**aSeries** holds only this series). The canvas is clipped to the area. The default does nothing.

```pascal
procedure DrawArea(aCanvas: TsgcUICanvas; const aRect: TsgcUIRect; const aSeries: TsgcChartSeriesArray; aCount: Integer; aScale: Double);
```

```cpp
void __fastcall DrawArea(TsgcUICanvas * aCanvas, const TsgcUIRect &aRect, const TsgcChartSeriesArray aSeries, int aCount, double aScale);
```

### HitTestArea

Hit test of a polar area or a cell, with the arguments of **DrawArea**. The default returns False.

```pascal
function HitTestArea(const aRect: TsgcUIRect; const aSeries: TsgcChartSeriesArray; aCount: Integer; X, Y: Double; var aHit: TsgcChartHitInfo): Boolean;
```

```cpp
bool __fastcall HitTestArea(const TsgcUIRect &aRect, const TsgcChartSeriesArray aSeries, int aCount, double X, double Y, TsgcChartHitInfo &aHit);
```

**Returns:** Boolean (virtual)

### HitTestPoint

Hit test of an XY series the interaction does not know, such as the heatmap. The default returns False.

```pascal
function HitTestPoint(const aPlot: TsgcUIRect; X, Y: Double; var aHit: TsgcChartHitInfo): Boolean;
```

```cpp
bool __fastcall HitTestPoint(const TsgcUIRect &aPlot, double X, double Y, TsgcChartHitInfo &aHit);
```

**Returns:** Boolean (virtual)

### TooltipText

Tooltip of a hit of this series; an empty string (the default) uses the interaction format. Several lines are drawn as plain lines.

```pascal
function TooltipText(const aHit: TsgcChartHitInfo): string;
```

```cpp
UnicodeString __fastcall TooltipText(const TsgcChartHitInfo &aHit);
```

**Returns:** string (virtual)

### AreaClick

A click on a hit of this series, after **OnSeriesClick**. Explode (pie) and drill (treemap) run here. The default does nothing.

```pascal
procedure AreaClick(const aHit: TsgcChartHitInfo);
```

```cpp
void __fastcall AreaClick(const TsgcChartHitInfo &aHit);
```

### LegendItemCount

Legend entries of the series, 1 by default; a pie returns one per slice.

```pascal
function LegendItemCount: Integer;
```

```cpp
int __fastcall LegendItemCount();
```

**Returns:** Integer (virtual)

### MeasureLegendItem

Size of legend entry **aItem**. The default is the symbol, a gap and **LegendText** on one line.

```pascal
procedure MeasureLegendItem(aCanvas: TsgcUICanvas; aItem: Integer; const aFont: TsgcUIFontStyle; aScale: Double; out aWidth, aHeight: Double);
```

```cpp
void __fastcall MeasureLegendItem(TsgcUICanvas * aCanvas, int aItem, const TsgcUIFontStyle &aFont, double aScale, double &aWidth, double &aHeight);
```

### DrawLegendItem

Paints legend entry **aItem** inside **aRect**. The default calls **DrawLegendSymbol** and draws **LegendText**.

```pascal
procedure DrawLegendItem(aCanvas: TsgcUICanvas; aItem: Integer; const aRect: TsgcUIRect; const aFont: TsgcUIFontStyle; aScale: Double);
```

```cpp
void __fastcall DrawLegendItem(TsgcUICanvas * aCanvas, int aItem, const TsgcUIRect &aRect, const TsgcUIFontStyle &aFont, double aScale);
```

### GetDataCategories

Run-time category texts for a category axis without **Categories**; True when **aList** was filled. The heatmap uses it for its line and cell labels. The default returns False.

```pascal
function GetDataCategories(aAxis: TsgcChartAxis; aList: TStrings): Boolean;
```

```cpp
bool __fastcall GetDataCategories(TsgcChartAxis * aAxis, TStrings * aList);
```

**Returns:** Boolean (virtual)

