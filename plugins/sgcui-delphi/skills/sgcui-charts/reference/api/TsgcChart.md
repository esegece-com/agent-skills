# TsgcChart

unit: sgcCharts_Chart

Add `sgcCharts_Chart` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcCharts_Chart

**TsgcChart** is the chart model: a `TComponent` descendant that holds the axes, the series, the title, subtitle, legend and margins and the theme and palette, but draws nothing by itself and depends on no visual control. A view (a VCL or FireMonkey control, or a headless renderer) calls **AddListener** to know when the model changed and **Render** to paint it onto a TsgcUICanvas. Because the model and the drawing are separate, the same TsgcChart can be shown by more than one view at once, or rendered straight to a PNG or SVG file with no view at all.

### Model and views

TsgcChart carries no drawing surface of its own: it is a plain component, not a control, so it can be built, populated and rendered from a service or a console application exactly as it can from a form. Series are themselves components with a **Chart** property (see TsgcChartSeries); assigning that property registers the series with the chart, and clearing it (or destroying the series) removes it. A view only needs three things from the model: **AddListener** to be told when to repaint, **Render** to do the painting, and **Scale** set to its HiDPI factor beforehand.

### Updates and notifications

Every change to the chart, its series or its axes calls **Invalidate**, which notifies the registered listeners immediately. Wrapping several changes between **BeginUpdate** and **EndUpdate** defers that notification until the matching **EndUpdate**, so a view repaints once instead of once per change.

### Example: Building and rendering a chart in code

```pascal
uses
  SysUtils, Math,
  sgcCharts_Chart, sgcCharts_Series, sgcCharts_Axis, sgcCharts_Types,
  sgcUICore_Canvas, sgcUICore_Canvas_Raster, sgcUICore_Canvas_SVG;

var
  vChart: TsgcChart;
  vSeries: TsgcChartSeries_Line;
  vAxisX, vAxisY: TsgcChartAxis;
  vRaster: TsgcUICanvas_Raster;
  vSVG: TsgcUICanvas_SVG;
  i: Integer;
begin
  vChart := TsgcChart.Create(nil);
  try
    vChart.Title.Text := 'Monthly Revenue';

    vAxisX := vChart.Axes.Add;
    vAxisX.Name := 'x';
    vAxisX.Position := capBottom;

    vAxisY := vChart.Axes.Add;
    vAxisY.Name := 'y';
    vAxisY.Position := capLeft;

    vSeries := TsgcChartSeries_Line.Create(nil);
    try
      vSeries.Chart := vChart;
      vSeries.AxisX := 'x';
      vSeries.AxisY := 'y';
      for i := 0 to 99 do
        vSeries.AddXY(i, Sin(i / 10) * 100);

      vRaster := TsgcUICanvas_Raster.Create(800, 400);
      try
        vChart.Scale := 1;
        vChart.Render(vRaster, sgcUIRect(0, 0, 800, 400));
        vRaster.SaveToPNGFile('chart.png');
      finally
        vRaster.Free;
      end;

      vSVG := TsgcUICanvas_SVG.Create(800, 400);
      try
        vChart.Render(vSVG, sgcUIRect(0, 0, 800, 400));
        vSVG.SaveToFile('chart.svg');
      finally
        vSVG.Free;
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

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `ContentRect: TsgcUIRect (read-only)` | [TsgcUIRect](../types/TsgcUIRect.md) | `__property TsgcUIRect ContentRect /* read-only */;` |  |
| `ContentScale: Double (read-only)` | `Double` | `__property double ContentScale /* read-only */;` |  |
| `PlotRect: TsgcUIRect (read-only)` | [TsgcUIRect](../types/TsgcUIRect.md) | `__property TsgcUIRect PlotRect /* read-only */;` | The plot rectangle computed by the last **Render**. |
| `AreaCount: Integer (read-only)` | `Integer` | `__property int AreaCount /* read-only */;` | The plot areas of the last **Render**, their rectangles and modes, and the area under a pixel. See Plot Areas. |
| `LegendRect: TsgcUIRect (read-only)` | [TsgcUIRect](../types/TsgcUIRect.md) | `__property TsgcUIRect LegendRect /* read-only */;` |  |
| `TitleRect: TsgcUIRect (read-only)` | [TsgcUIRect](../types/TsgcUIRect.md) | `__property TsgcUIRect TitleRect /* read-only */;` |  |
| `LegendEntryCount: Integer (read-only)` | `Integer` | `__property int LegendEntryCount /* read-only */;` | The number of legend entries drawn by the last **Render**, and how many entries did not fit and are summed up by the "+N more" entry. See Legend layout and hit testing. |
| `LegendHiddenCount: Integer (read-only)` | `Integer` | `__property int LegendHiddenCount /* read-only */;` | The number of legend entries drawn by the last **Render**, and how many entries did not fit and are summed up by the "+N more" entry. See Legend layout and hit testing. |
| `FormatSettings: TFormatSettings` | `TFormatSettings` | `__property TFormatSettings FormatSettings;` |  |
| `Scale: Double` | `Double` | `__property double Scale;` | HiDPI factor. The view sets it before calling **Render**; changing it raises no notification. |
| `SeriesCount: Integer (read-only)` | `Integer` | `__property int SeriesCount /* read-only */;` | Number of series whose **Chart** property points at this chart. |
| `Series[Index: Integer]: TsgcChartSeries (read-only)` | [TsgcChartSeries](../types/TsgcChartSeries.md) | `__property TsgcChartSeries * Series[Index: Integer] /* read-only */;` | The series at Index, 0 based. |
| `Theme: TsgcUITheme` | [TsgcUITheme](../types/TsgcUITheme.md) | `__property TsgcUITheme Theme;` | `utDefault`, `utLight`, `utDark` or `utCustom`. Default `utDefault`, which follows the application theme. See Themes and Palette. |
| `Axes: TsgcChartAxes` | [TsgcChartAxes](../types/TsgcChartAxes.md) | `__property TsgcChartAxes * Axes;` | The axis collection. See Axes. |
| `Panes: TsgcChartPanes` | [TsgcChartPanes](../types/TsgcChartPanes.md) | `__property TsgcChartPanes * Panes;` |  |
| `Drawings: TsgcChartDrawings` | [TsgcChartDrawings](../types/TsgcChartDrawings.md) | `__property TsgcChartDrawings * Drawings;` |  |
| `Annotations: TsgcChartAnnotations` | [TsgcChartAnnotations](../types/TsgcChartAnnotations.md) | `__property TsgcChartAnnotations * Annotations;` | Text, lines, rectangles, bands and callouts anchored to data values, drawn after the series and clipped to the pane of their vertical axis. Not interactive and not saved to JSON. See Annotations. |
| `RangeSelector: TsgcChartRangeSelector` | [TsgcChartRangeSelector](../types/TsgcChartRangeSelector.md) | `__property TsgcChartRangeSelector * RangeSelector;` | A strip below the plot with an overview of the whole data range and a window over the range of the X axis; dragging the window or its edges pans and zooms the axis and fires **OnRangeChange**. Hidden by default. See Range Selector. |
| `Title: TsgcChartTitle` | [TsgcChartTitle](../types/TsgcChartTitle.md) | `__property TsgcChartTitle * Title;` | See Title, Legend and Margins. |
| `Subtitle: TsgcChartTitle` | [TsgcChartTitle](../types/TsgcChartTitle.md) | `__property TsgcChartTitle * Subtitle;` | See Title, Legend and Margins. |
| `Legend: TsgcChartLegend` | [TsgcChartLegend](../types/TsgcChartLegend.md) | `__property TsgcChartLegend * Legend;` | See Title, Legend and Margins. |
| `Margins: TsgcChartMargins` | [TsgcChartMargins](../types/TsgcChartMargins.md) | `__property TsgcChartMargins * Margins;` | See Title, Legend and Margins. |
| `BackgroundColor: TsgcUIColor` | `TsgcUIColor` | `__property TsgcUIColor BackgroundColor;` | Stored only when **Theme** is `utCustom`. Setting either one directly switches **Theme** to `utCustom`, unless the component is loading from a stream. |
| `PlotBackgroundColor: TsgcUIColor` | `TsgcUIColor` | `__property TsgcUIColor PlotBackgroundColor;` | Stored only when **Theme** is `utCustom`. Setting either one directly switches **Theme** to `utCustom`, unless the component is loading from a stream. |
| `Palette: TsgcChartPalette` | [TsgcChartPalette](../types/TsgcChartPalette.md) | `__property TsgcChartPalette * Palette;` | The 8 automatic series colours. See Themes and Palette. |
| `MaxFPS: Integer` | `Integer` | `__property int MaxFPS;` | Repaint cap the views are expected to honour. Default 60. |
| `TimeWindow: Double` | `Double` | `__property double TimeWindow;` | Seconds, default 0 (off). While non-zero, an automatic numeric or date-time bottom axis shows `[newest X - TimeWindow, newest X]` instead of the full data range. |
| `MirrorPlot: Boolean` | `Boolean` | `__property bool MirrorPlot;` |  |
| `Interaction: TsgcChartInteraction` | [TsgcChartInteraction](../types/TsgcChartInteraction.md) | `__property TsgcChartInteraction * Interaction;` |  |

## Events

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `OnCrosshairMove: TsgcChartHitEvent` | [TsgcChartHitEvent](../types/TsgcChartHitEvent.md) | `__property TsgcChartHitEvent OnCrosshairMove;` | The pointer moved over the plot. See TsgcChartInteraction. |
| `OnSeriesClick: TsgcChartHitEvent` | [TsgcChartHitEvent](../types/TsgcChartHitEvent.md) | `__property TsgcChartHitEvent OnSeriesClick;` | A click on a point. See TsgcChartInteraction. |
| `OnZoom: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnZoom;` | After an interactive zoom, pan or reset. See TsgcChartInteraction. |
| `OnRangeChange: TsgcChartRangeChangeEvent` | [TsgcChartRangeChangeEvent](../types/TsgcChartRangeChangeEvent.md) | `__property TsgcChartRangeChangeEvent OnRangeChange;` | The range selector changed the range of its X axis (a drag of the window or of an edge, **SetWindow**, **FollowLatest**); **aMin** and **aMax** are axis values. See Range Selector. |

## Methods

Delphi

```pascal
procedure BeginUpdate;
procedure EndUpdate;
procedure Invalidate;
procedure ApplyISA101Theme;
procedure AddListener(aEvent: TNotifyEvent);
procedure RemoveListener(aEvent: TNotifyEvent);
procedure InvalidateOverlay;
procedure AddOverlayListener(aEvent: TNotifyEvent);
procedure RemoveOverlayListener(aEvent: TNotifyEvent);
procedure Render(aCanvas: TsgcUICanvas; const aRect: TsgcUIRect; aInteractive: Boolean = False);
procedure RenderContent(aCanvas: TsgcUICanvas; const aRect: TsgcUIRect);
procedure RenderOverlay(aCanvas: TsgcUICanvas; aInteractive: Boolean);
function FindAxis(const aName: string): TsgcChartAxis;
function AxisRect(aAxis: TsgcChartAxis): TsgcUIRect;
function HasPanes: Boolean;
function AxisPlotRect(aAxis: TsgcChartAxis): TsgcUIRect;
function SeriesPlotRect(aSeries: TsgcChartSeries): TsgcUIRect;
function AreaRect(aIndex: Integer): TsgcUIRect;
function AreaMode(aIndex: Integer): TsgcChartPlotMode;
function AreaAt(X, Y: Double): Integer;
function PlotX(X, Y: Double; aAlways: Boolean = False): Double;
function SeriesAreaRect(aSeries: TsgcChartSeries): TsgcUIRect;
function IsSeriesDrawn(aSeries: TsgcChartSeries): Boolean;
function PaneRect(aIndex: Integer): TsgcUIRect;
function SplitterAt(X, Y: Double): Integer;
procedure MoveSplitter(aIndex: Integer; Y: Double);
function LegendEntryRect(aIndex: Integer): TsgcUIRect;
function LegendEntryAt(X, Y: Double; out aSeries: TsgcChartSeries; out aItem: Integer): Integer;
```

C++Builder

```cpp
void __fastcall BeginUpdate();
void __fastcall EndUpdate();
void __fastcall Invalidate();
void __fastcall ApplyISA101Theme();
void __fastcall AddListener(TNotifyEvent aEvent);
void __fastcall RemoveListener(TNotifyEvent aEvent);
void __fastcall InvalidateOverlay();
void __fastcall AddOverlayListener(TNotifyEvent aEvent);
void __fastcall RemoveOverlayListener(TNotifyEvent aEvent);
void __fastcall Render(TsgcUICanvas * aCanvas, const TsgcUIRect &aRect, bool aInteractive = False);
void __fastcall RenderContent(TsgcUICanvas * aCanvas, const TsgcUIRect &aRect);
void __fastcall RenderOverlay(TsgcUICanvas * aCanvas, bool aInteractive);
TsgcChartAxis * __fastcall FindAxis(const UnicodeString aName);
TsgcUIRect __fastcall AxisRect(TsgcChartAxis * aAxis);
bool __fastcall HasPanes();
TsgcUIRect __fastcall AxisPlotRect(TsgcChartAxis * aAxis);
TsgcUIRect __fastcall SeriesPlotRect(TsgcChartSeries * aSeries);
TsgcUIRect __fastcall AreaRect(int aIndex);
TsgcChartPlotMode __fastcall AreaMode(int aIndex);
int __fastcall AreaAt(double X, double Y);
double __fastcall PlotX(double X, double Y, bool aAlways = False);
TsgcUIRect __fastcall SeriesAreaRect(TsgcChartSeries * aSeries);
bool __fastcall IsSeriesDrawn(TsgcChartSeries * aSeries);
TsgcUIRect __fastcall PaneRect(int aIndex);
int __fastcall SplitterAt(double X, double Y);
void __fastcall MoveSplitter(int aIndex, double Y);
TsgcUIRect __fastcall LegendEntryRect(int aIndex);
int __fastcall LegendEntryAt(double X, double Y, TsgcChartSeries * &aSeries, int &aItem);
```

| Methods | Description |
| --- | --- |
| `BeginUpdate` | Brackets several changes so the listeners are notified once, at **EndUpdate**, instead of after every change. |
| `EndUpdate` | Brackets several changes so the listeners are notified once, at **EndUpdate**, instead of after every change. |
| `Invalidate` | Notifies the listeners now, or defers the notification to the matching **EndUpdate** when an update is open. |
| `ApplyISA101Theme` | Applies the ISA-101 high performance HMI colours (grey background, muted palette) and sets **Theme** to `utCustom`. Does nothing while the chart shows the high contrast colours. See ISA-101 high performance HMI. |
| `AddListener` | Registers an event a view calls back through when the chart needs repainting. |
| `RemoveListener` | Unregisters a listener added with **AddListener**. |
| `Render` | Paints the background, title, subtitle, legend, axes and every visible series inside **aRect** (device pixels) of **aCanvas**. See Canvas. |
| `FindAxis` | The axis with this Name (case insensitive), nil when none. |
| `AxisRect` | The band the last **Render** reserved for aAxis outside the plot; an empty rectangle when unknown. |
| `AreaRect` | The plot areas of the last **Render**, their rectangles and modes, and the area under a pixel. See Plot Areas. |
| `AreaMode` | The plot areas of the last **Render**, their rectangles and modes, and the area under a pixel. See Plot Areas. |
| `AreaAt` | The plot areas of the last **Render**, their rectangles and modes, and the area under a pixel. See Plot Areas. |
| `SeriesAreaRect` | Where the last **Render** drew a series, and whether it drew it at all. |
| `IsSeriesDrawn` | Where the last **Render** drew a series, and whether it drew it at all. |
| `LegendEntryRect` | The rectangle of a legend entry of the last **Render**; an empty rectangle when aIndex is out of range. |
| `LegendEntryAt` | The index of the legend entry under the chart pixel X, Y, -1 when none. aSeries and aItem are the series and its legend item; nil and -1 for the "+N more" entry. See Legend layout and hit testing. |

## Method details

### BeginUpdate

Brackets several changes so the listeners are notified once, at **EndUpdate**, instead of after every change.

```pascal
procedure BeginUpdate;
```

```cpp
void __fastcall BeginUpdate();
```

### EndUpdate

Brackets several changes so the listeners are notified once, at **EndUpdate**, instead of after every change.

```pascal
procedure EndUpdate;
```

```cpp
void __fastcall EndUpdate();
```

### Invalidate

Notifies the listeners now, or defers the notification to the matching **EndUpdate** when an update is open.

```pascal
procedure Invalidate;
```

```cpp
void __fastcall Invalidate();
```

### ApplyISA101Theme

Applies the ISA-101 high performance HMI colours (grey background, muted palette) and sets **Theme** to `utCustom`. Does nothing while the chart shows the high contrast colours. See ISA-101 high performance HMI.

```pascal
procedure ApplyISA101Theme;
```

```cpp
void __fastcall ApplyISA101Theme();
```

### AddListener

Registers an event a view calls back through when the chart needs repainting.

```pascal
procedure AddListener(aEvent: TNotifyEvent);
```

```cpp
void __fastcall AddListener(TNotifyEvent aEvent);
```

### RemoveListener

Unregisters a listener added with **AddListener**.

```pascal
procedure RemoveListener(aEvent: TNotifyEvent);
```

```cpp
void __fastcall RemoveListener(TNotifyEvent aEvent);
```

### Render

Paints the background, title, subtitle, legend, axes and every visible series inside **aRect** (device pixels) of **aCanvas**. See Canvas.

```pascal
procedure Render(aCanvas: TsgcUICanvas; const aRect: TsgcUIRect; aInteractive: Boolean = False);
```

```cpp
void __fastcall Render(TsgcUICanvas * aCanvas, const TsgcUIRect &aRect, bool aInteractive = False);
```

### FindAxis

The axis with this Name (case insensitive), nil when none.

```pascal
function FindAxis(const aName: string): TsgcChartAxis;
```

```cpp
TsgcChartAxis * __fastcall FindAxis(const UnicodeString aName);
```

**Returns:** TsgcChartAxis

### AxisRect

The band the last **Render** reserved for aAxis outside the plot; an empty rectangle when unknown.

```pascal
function AxisRect(aAxis: TsgcChartAxis): TsgcUIRect;
```

```cpp
TsgcUIRect __fastcall AxisRect(TsgcChartAxis * aAxis);
```

**Returns:** TsgcUIRect

### AreaRect

The plot areas of the last **Render**, their rectangles and modes, and the area under a pixel. See Plot Areas.

```pascal
function AreaRect(aIndex: Integer): TsgcUIRect;
```

```cpp
TsgcUIRect __fastcall AreaRect(int aIndex);
```

**Returns:** Integer, TsgcUIRect, TsgcChartPlotMode, Integer

### AreaMode

The plot areas of the last **Render**, their rectangles and modes, and the area under a pixel. See Plot Areas.

```pascal
function AreaMode(aIndex: Integer): TsgcChartPlotMode;
```

```cpp
TsgcChartPlotMode __fastcall AreaMode(int aIndex);
```

**Returns:** Integer, TsgcUIRect, TsgcChartPlotMode, Integer

### AreaAt

The plot areas of the last **Render**, their rectangles and modes, and the area under a pixel. See Plot Areas.

```pascal
function AreaAt(X, Y: Double): Integer;
```

```cpp
int __fastcall AreaAt(double X, double Y);
```

**Returns:** Integer, TsgcUIRect, TsgcChartPlotMode, Integer

### SeriesAreaRect

Where the last **Render** drew a series, and whether it drew it at all.

```pascal
function SeriesAreaRect(aSeries: TsgcChartSeries): TsgcUIRect;
```

```cpp
TsgcUIRect __fastcall SeriesAreaRect(TsgcChartSeries * aSeries);
```

**Returns:** TsgcUIRect, Boolean

### IsSeriesDrawn

Where the last **Render** drew a series, and whether it drew it at all.

```pascal
function IsSeriesDrawn(aSeries: TsgcChartSeries): Boolean;
```

```cpp
bool __fastcall IsSeriesDrawn(TsgcChartSeries * aSeries);
```

**Returns:** TsgcUIRect, Boolean

### LegendEntryRect

The rectangle of a legend entry of the last **Render**; an empty rectangle when aIndex is out of range.

```pascal
function LegendEntryRect(aIndex: Integer): TsgcUIRect;
```

```cpp
TsgcUIRect __fastcall LegendEntryRect(int aIndex);
```

**Returns:** TsgcUIRect

### LegendEntryAt

The index of the legend entry under the chart pixel X, Y, -1 when none. aSeries and aItem are the series and its legend item; nil and -1 for the "+N more" entry. See Legend layout and hit testing.

```pascal
function LegendEntryAt(X, Y: Double; out aSeries: TsgcChartSeries; out aItem: Integer): Integer;
```

```cpp
int __fastcall LegendEntryAt(double X, double Y, TsgcChartSeries * &aSeries, int &aItem);
```

**Returns:** Integer

