# TsgcChart

namespace: esegece.sgcCharts
assembly: esegece.sgcCharts
host: none (model, shared by every host)
delphi: TsgcChart (unit sgcCharts_Chart)

Add `using esegece.sgcCharts;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `TsgcChartAnnotations Annotations { get; set; }` | [TsgcChartAnnotations](../types/TsgcChartAnnotations.md) |
| `int AreaCount { get; }` | `int` |
| `TsgcChartAxes Axes { get; }` | [TsgcChartAxes](../types/TsgcChartAxes.md) |
| `uint BackgroundColor { get; set; }` | `uint` |
| `TsgcUIRect ContentRect { get; }` | [TsgcUIRect](../types/TsgcUIRect.md) |
| `double ContentScale { get; }` | `double` |
| `TsgcChartDrawings Drawings { get; set; }` | [TsgcChartDrawings](../types/TsgcChartDrawings.md) |
| `TsgcChartInteraction Interaction { get; set; }` | [TsgcChartInteraction](../types/TsgcChartInteraction.md) |
| `TsgcChartLegend Legend { get; set; }` | [TsgcChartLegend](../types/TsgcChartLegend.md) |
| `TsgcUIRect LegendRect { get; }` | [TsgcUIRect](../types/TsgcUIRect.md) |
| `TsgcChartMargins Margins { get; set; }` | [TsgcChartMargins](../types/TsgcChartMargins.md) |
| `int MaxFPS { get; set; }` | `int` |
| `bool MirrorPlot { get; set; }` | `bool` |
| `TsgcChartHitEvent OnCrosshairMove { get; set; }` | [TsgcChartHitEvent](../types/TsgcChartHitEvent.md) |
| `TsgcChartHitEvent OnSeriesClick { get; set; }` | [TsgcChartHitEvent](../types/TsgcChartHitEvent.md) |
| `TsgcChartNotifyEvent OnZoom { get; set; }` | [TsgcChartNotifyEvent](../types/TsgcChartNotifyEvent.md) |
| `TsgcChartPalette Palette { get; set; }` | [TsgcChartPalette](../types/TsgcChartPalette.md) |
| `TsgcChartPanes Panes { get; set; }` | [TsgcChartPanes](../types/TsgcChartPanes.md) |
| `uint PlotBackgroundColor { get; set; }` | `uint` |
| `TsgcUIRect PlotRect { get; }` | [TsgcUIRect](../types/TsgcUIRect.md) |
| `double Scale { get; set; }` | `double` |
| `int SeriesCount { get; }` | `int` |
| `TsgcChartTitle Subtitle { get; set; }` | [TsgcChartTitle](../types/TsgcChartTitle.md) |
| `TsgcUITheme Theme { get; set; }` | [TsgcUITheme](../types/TsgcUITheme.md) |
| `double TimeWindow { get; set; }` | `double` |
| `TsgcChartTitle Title { get; set; }` | [TsgcChartTitle](../types/TsgcChartTitle.md) |
| `TsgcUIRect TitleRect { get; }` | [TsgcUIRect](../types/TsgcUIRect.md) |

## Methods

| Method | Returns |
| --- | --- |
| `void AddListener(TsgcChartNotifyEvent aEvent)` | `void` |
| `void AddOverlayListener(TsgcChartNotifyEvent aEvent)` | `void` |
| `void ApplyISA101Theme()` | `void` |
| `int AreaAt(double X, double Y)` | `int` |
| `TsgcChartPlotMode AreaMode(int aIndex)` | [TsgcChartPlotMode](../types/TsgcChartPlotMode.md) |
| `TsgcUIRect AreaRect(int aIndex)` | [TsgcUIRect](../types/TsgcUIRect.md) |
| `TsgcUIRect AxisPlotRect(TsgcChartAxis aAxis)` | [TsgcUIRect](../types/TsgcUIRect.md) |
| `TsgcUIRect AxisRect(TsgcChartAxis aAxis)` | [TsgcUIRect](../types/TsgcUIRect.md) |
| `void BeginUpdate()` | `void` |
| `void Dispose()` | `void` |
| `void EndUpdate()` | `void` |
| `TsgcChartAxis FindAxis(string aName)` | [TsgcChartAxis](../types/TsgcChartAxis.md) |
| `bool HasPanes()` | `bool` |
| `void Invalidate()` | `void` |
| `void InvalidateOverlay()` | `void` |
| `bool IsSeriesDrawn(TsgcChartSeries aSeries)` | `bool` |
| `void MoveSplitter(int aIndex, double Y)` | `void` |
| `TsgcUIRect PaneRect(int aIndex)` | [TsgcUIRect](../types/TsgcUIRect.md) |
| `double PlotX(double X, double Y, bool aAlways)` | `double` |
| `void RemoveListener(TsgcChartNotifyEvent aEvent)` | `void` |
| `void RemoveOverlayListener(TsgcChartNotifyEvent aEvent)` | `void` |
| `void Render(TsgcUICanvas aCanvas, TsgcUIRect aRect, bool aInteractive)` | `void` |
| `void RenderContent(TsgcUICanvas aCanvas, TsgcUIRect aRect)` | `void` |
| `void RenderOverlay(TsgcUICanvas aCanvas, bool aInteractive)` | `void` |
| `TsgcChartSeries Series(int Index)` | [TsgcChartSeries](../types/TsgcChartSeries.md) |
| `TsgcUIRect SeriesAreaRect(TsgcChartSeries aSeries)` | [TsgcUIRect](../types/TsgcUIRect.md) |
| `TsgcUIRect SeriesPlotRect(TsgcChartSeries aSeries)` | [TsgcUIRect](../types/TsgcUIRect.md) |
| `int SplitterAt(double X, double Y)` | `int` |

