# TsgcChart

namespace: esegece.sgcCharts
assembly: esegece.sgcCharts
host: none (model, shared by every host)
delphi: TsgcChart (unit sgcCharts_Chart)

Add `using esegece.sgcCharts;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcCharts_Chart

**TsgcChart** is the chart model: a `TComponent` descendant that holds the axes, the series, the title, subtitle, legend and margins and the theme and palette, but draws nothing by itself and depends on no visual control. A view (a VCL or FireMonkey control, or a headless renderer) calls **AddListener** to know when the model changed and **Render** to paint it onto a TsgcUICanvas. Because the model and the drawing are separate, the same TsgcChart can be shown by more than one view at once, or rendered straight to a PNG or SVG file with no view at all.

### Model and views

TsgcChart carries no drawing surface of its own: it is a plain component, not a control, so it can be built, populated and rendered from a service or a console application exactly as it can from a form. Series are themselves components with a **Chart** property (see TsgcChartSeries); assigning that property registers the series with the chart, and clearing it (or destroying the series) removes it. A view only needs three things from the model: **AddListener** to be told when to repaint, **Render** to do the painting, and **Scale** set to its HiDPI factor beforehand.

### Updates and notifications

Every change to the chart, its series or its axes calls **Invalidate**, which notifies the registered listeners immediately. Wrapping several changes between **BeginUpdate** and **EndUpdate** defers that notification until the matching **EndUpdate**, so a view repaints once instead of once per change.

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `TsgcChartAnnotations Annotations { get; set; }` | [TsgcChartAnnotations](../types/TsgcChartAnnotations.md) | Text, lines, rectangles, bands and callouts anchored to data values, drawn after the series and clipped to the pane of their vertical axis. Not interactive and not saved to JSON. See Annotations. |
| `int AreaCount { get; }` | `int` | The plot areas of the last **Render**, their rectangles and modes, and the area under a pixel. See Plot Areas. |
| `TsgcChartAxes Axes { get; }` | [TsgcChartAxes](../types/TsgcChartAxes.md) | The axis collection. See Axes. |
| `uint BackgroundColor { get; set; }` | `uint` | Stored only when **Theme** is `utCustom`. Setting either one directly switches **Theme** to `utCustom`, unless the component is loading from a stream. |
| `TsgcUIRect ContentRect { get; }` | [TsgcUIRect](../types/TsgcUIRect.md) | |
| `double ContentScale { get; }` | `double` | |
| `TsgcChartDrawings Drawings { get; set; }` | [TsgcChartDrawings](../types/TsgcChartDrawings.md) | |
| `CultureInfo FormatCulture { get; set; }` | `CultureInfo` | |
| `TsgcChartInteraction Interaction { get; set; }` | [TsgcChartInteraction](../types/TsgcChartInteraction.md) | |
| `TsgcChartLegend Legend { get; set; }` | [TsgcChartLegend](../types/TsgcChartLegend.md) | See Title, Legend and Margins. |
| `int LegendEntryCount { get; }` | `int` | The number of legend entries drawn by the last **Render**, and how many entries did not fit and are summed up by the "+N more" entry. See Legend layout and hit testing. |
| `int LegendHiddenCount { get; }` | `int` | The number of legend entries drawn by the last **Render**, and how many entries did not fit and are summed up by the "+N more" entry. See Legend layout and hit testing. |
| `TsgcUIRect LegendRect { get; }` | [TsgcUIRect](../types/TsgcUIRect.md) | |
| `TsgcChartMargins Margins { get; set; }` | [TsgcChartMargins](../types/TsgcChartMargins.md) | See Title, Legend and Margins. |
| `int MaxFPS { get; set; }` | `int` | Repaint cap the views are expected to honour. Default 60. |
| `bool MirrorPlot { get; set; }` | `bool` | |
| `TsgcChartHitEvent OnCrosshairMove { get; set; }` | [TsgcChartHitEvent](../types/TsgcChartHitEvent.md) | The pointer moved over the plot. See TsgcChartInteraction. |
| `TsgcChartRangeChangeEvent OnRangeChange { get; set; }` | [TsgcChartRangeChangeEvent](../types/TsgcChartRangeChangeEvent.md) | The range selector changed the range of its X axis (a drag of the window or of an edge, **SetWindow**, **FollowLatest**); **aMin** and **aMax** are axis values. See Range Selector. |
| `TsgcChartHitEvent OnSeriesClick { get; set; }` | [TsgcChartHitEvent](../types/TsgcChartHitEvent.md) | A click on a point. See TsgcChartInteraction. |
| `TsgcChartNotifyEvent OnZoom { get; set; }` | [TsgcChartNotifyEvent](../types/TsgcChartNotifyEvent.md) | After an interactive zoom, pan or reset. See TsgcChartInteraction. |
| `TsgcChartPalette Palette { get; set; }` | [TsgcChartPalette](../types/TsgcChartPalette.md) | The 8 automatic series colours. See Themes and Palette. |
| `TsgcChartPanes Panes { get; set; }` | [TsgcChartPanes](../types/TsgcChartPanes.md) | |
| `uint PlotBackgroundColor { get; set; }` | `uint` | Stored only when **Theme** is `utCustom`. Setting either one directly switches **Theme** to `utCustom`, unless the component is loading from a stream. |
| `TsgcUIRect PlotRect { get; }` | [TsgcUIRect](../types/TsgcUIRect.md) | The plot rectangle computed by the last **Render**. |
| `TsgcChartRangeSelector RangeSelector { get; set; }` | [TsgcChartRangeSelector](../types/TsgcChartRangeSelector.md) | A strip below the plot with an overview of the whole data range and a window over the range of the X axis; dragging the window or its edges pans and zooms the axis and fires **OnRangeChange**. Hidden by default. See Range Selector. |
| `double Scale { get; set; }` | `double` | HiDPI factor. The view sets it before calling **Render**; changing it raises no notification. |
| `int SeriesCount { get; }` | `int` | Number of series whose **Chart** property points at this chart. |
| `TsgcChartTitle Subtitle { get; set; }` | [TsgcChartTitle](../types/TsgcChartTitle.md) | See Title, Legend and Margins. |
| `TsgcUITheme Theme { get; set; }` | [TsgcUITheme](../types/TsgcUITheme.md) | `utDefault`, `utLight`, `utDark` or `utCustom`. Default `utDefault`, which follows the application theme. See Themes and Palette. |
| `double TimeWindow { get; set; }` | `double` | Seconds, default 0 (off). While non-zero, an automatic numeric or date-time bottom axis shows `[newest X - TimeWindow, newest X]` instead of the full data range. |
| `TsgcChartTitle Title { get; set; }` | [TsgcChartTitle](../types/TsgcChartTitle.md) | See Title, Legend and Margins. |
| `TsgcUIRect TitleRect { get; }` | [TsgcUIRect](../types/TsgcUIRect.md) | |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `void AddListener(TsgcChartNotifyEvent aEvent)` | `void` | Registers an event a view calls back through when the chart needs repainting. |
| `void AddOverlayListener(TsgcChartNotifyEvent aEvent)` | `void` | |
| `void ApplyISA101Theme()` | `void` | Applies the ISA-101 high performance HMI colours (grey background, muted palette) and sets **Theme** to `utCustom`. Does nothing while the chart shows the high contrast colours. See ISA-101 high performance HMI. |
| `int AreaAt(double X, double Y)` | `int` | The plot areas of the last **Render**, their rectangles and modes, and the area under a pixel. See Plot Areas. |
| `TsgcChartPlotMode AreaMode(int aIndex)` | [TsgcChartPlotMode](../types/TsgcChartPlotMode.md) | The plot areas of the last **Render**, their rectangles and modes, and the area under a pixel. See Plot Areas. |
| `TsgcUIRect AreaRect(int aIndex)` | [TsgcUIRect](../types/TsgcUIRect.md) | The plot areas of the last **Render**, their rectangles and modes, and the area under a pixel. See Plot Areas. |
| `TsgcUIRect AxisPlotRect(TsgcChartAxis aAxis)` | [TsgcUIRect](../types/TsgcUIRect.md) | |
| `TsgcUIRect AxisRect(TsgcChartAxis aAxis)` | [TsgcUIRect](../types/TsgcUIRect.md) | The band the last **Render** reserved for aAxis outside the plot; an empty rectangle when unknown. |
| `void BeginUpdate()` | `void` | Brackets several changes so the listeners are notified once, at **EndUpdate**, instead of after every change. |
| `void Dispose()` | `void` | |
| `void EndUpdate()` | `void` | Brackets several changes so the listeners are notified once, at **EndUpdate**, instead of after every change. |
| `TsgcChartAxis FindAxis(string aName)` | [TsgcChartAxis](../types/TsgcChartAxis.md) | The axis with this Name (case insensitive), nil when none. |
| `bool HasPanes()` | `bool` | |
| `void Invalidate()` | `void` | Notifies the listeners now, or defers the notification to the matching **EndUpdate** when an update is open. |
| `void InvalidateOverlay()` | `void` | |
| `bool IsSeriesDrawn(TsgcChartSeries aSeries)` | `bool` | Where the last **Render** drew a series, and whether it drew it at all. |
| `int LegendEntryAt(double X, double Y, out TsgcChartSeries aSeries, out int aItem)` | `int` | The index of the legend entry under the chart pixel X, Y, -1 when none. aSeries and aItem are the series and its legend item; null and -1 for the "+N more" entry. See Legend layout and hit testing. |
| `TsgcUIRect LegendEntryRect(int aIndex)` | [TsgcUIRect](../types/TsgcUIRect.md) | The rectangle of a legend entry of the last **Render**; an empty rectangle when aIndex is out of range. |
| `void MoveSplitter(int aIndex, double Y)` | `void` | |
| `TsgcUIRect PaneRect(int aIndex)` | [TsgcUIRect](../types/TsgcUIRect.md) | |
| `double PlotX(double X, double Y, bool aAlways)` | `double` | |
| `void RemoveListener(TsgcChartNotifyEvent aEvent)` | `void` | Unregisters a listener added with **AddListener**. |
| `void RemoveOverlayListener(TsgcChartNotifyEvent aEvent)` | `void` | |
| `void Render(TsgcUICanvas aCanvas, TsgcUIRect aRect, bool aInteractive)` | `void` | Paints the background, title, subtitle, legend, axes and every visible series inside **aRect** (device pixels) of **aCanvas**. See Canvas. |
| `void RenderContent(TsgcUICanvas aCanvas, TsgcUIRect aRect)` | `void` | |
| `void RenderOverlay(TsgcUICanvas aCanvas, bool aInteractive)` | `void` | |
| `TsgcChartSeries Series(int Index)` | [TsgcChartSeries](../types/TsgcChartSeries.md) | The series at Index, 0 based. |
| `TsgcUIRect SeriesAreaRect(TsgcChartSeries aSeries)` | [TsgcUIRect](../types/TsgcUIRect.md) | Where the last **Render** drew a series, and whether it drew it at all. |
| `TsgcUIRect SeriesPlotRect(TsgcChartSeries aSeries)` | [TsgcUIRect](../types/TsgcUIRect.md) | |
| `int SplitterAt(double X, double Y)` | `int` | |

