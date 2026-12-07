# TsgcChart

namespace: esegece.sgcCharts
assembly: esegece.sgcCharts

## Properties

| Property | Type |
| --- | --- |
| `TsgcChartAnnotations Annotations { get; set; }` | `TsgcChartAnnotations` |
| `int AreaCount { get; }` | `int` |
| `TsgcChartAxes Axes { get; }` | `TsgcChartAxes` |
| `uint BackgroundColor { get; set; }` | `uint` |
| `TsgcUIRect ContentRect { get; }` | [TsgcUIRect](TsgcUIRect.md) |
| `double ContentScale { get; }` | `double` |
| `TsgcChartDrawings Drawings { get; set; }` | `TsgcChartDrawings` |
| `CultureInfo FormatCulture { get; set; }` | `CultureInfo` |
| `TsgcChartInteraction Interaction { get; set; }` | `TsgcChartInteraction` |
| `TsgcChartLegend Legend { get; set; }` | `TsgcChartLegend` |
| `int LegendEntryCount { get; }` | `int` |
| `int LegendHiddenCount { get; }` | `int` |
| `TsgcUIRect LegendRect { get; }` | [TsgcUIRect](TsgcUIRect.md) |
| `TsgcChartMargins Margins { get; set; }` | `TsgcChartMargins` |
| `int MaxFPS { get; set; }` | `int` |
| `bool MirrorPlot { get; set; }` | `bool` |
| `TsgcChartHitEvent OnCrosshairMove { get; set; }` | [TsgcChartHitEvent](TsgcChartHitEvent.md) |
| `TsgcChartRangeChangeEvent OnRangeChange { get; set; }` | `TsgcChartRangeChangeEvent` |
| `TsgcChartHitEvent OnSeriesClick { get; set; }` | [TsgcChartHitEvent](TsgcChartHitEvent.md) |
| `TsgcChartNotifyEvent OnZoom { get; set; }` | `TsgcChartNotifyEvent` |
| `TsgcChartPalette Palette { get; set; }` | `TsgcChartPalette` |
| `TsgcChartPanes Panes { get; set; }` | `TsgcChartPanes` |
| `uint PlotBackgroundColor { get; set; }` | `uint` |
| `TsgcUIRect PlotRect { get; }` | [TsgcUIRect](TsgcUIRect.md) |
| `TsgcChartRangeSelector RangeSelector { get; set; }` | `TsgcChartRangeSelector` |
| `double Scale { get; set; }` | `double` |
| `int SeriesCount { get; }` | `int` |
| `TsgcChartTitle Subtitle { get; set; }` | `TsgcChartTitle` |
| `TsgcUITheme Theme { get; set; }` | [TsgcUITheme](TsgcUITheme.md) |
| `double TimeWindow { get; set; }` | `double` |
| `TsgcChartTitle Title { get; set; }` | `TsgcChartTitle` |
| `TsgcUIRect TitleRect { get; }` | [TsgcUIRect](TsgcUIRect.md) |

## Methods

| Method | Returns |
| --- | --- |
| `void AddListener(TsgcChartNotifyEvent aEvent)` | `void` |
| `void AddOverlayListener(TsgcChartNotifyEvent aEvent)` | `void` |
| `void ApplyISA101Theme()` | `void` |
| `int AreaAt(double X, double Y)` | `int` |
| `TsgcChartPlotMode AreaMode(int aIndex)` | `TsgcChartPlotMode` |
| `TsgcUIRect AreaRect(int aIndex)` | [TsgcUIRect](TsgcUIRect.md) |
| `TsgcUIRect AxisPlotRect(TsgcChartAxis aAxis)` | [TsgcUIRect](TsgcUIRect.md) |
| `TsgcUIRect AxisRect(TsgcChartAxis aAxis)` | [TsgcUIRect](TsgcUIRect.md) |
| `void BeginUpdate()` | `void` |
| `void Dispose()` | `void` |
| `void EndUpdate()` | `void` |
| `TsgcChartAxis FindAxis(string aName)` | [TsgcChartAxis](TsgcChartAxis.md) |
| `bool HasPanes()` | `bool` |
| `void Invalidate()` | `void` |
| `void InvalidateOverlay()` | `void` |
| `bool IsSeriesDrawn(TsgcChartSeries aSeries)` | `bool` |
| `int LegendEntryAt(double X, double Y, out TsgcChartSeries aSeries, out int aItem)` | `int` |
| `TsgcUIRect LegendEntryRect(int aIndex)` | [TsgcUIRect](TsgcUIRect.md) |
| `void MoveSplitter(int aIndex, double Y)` | `void` |
| `TsgcUIRect PaneRect(int aIndex)` | [TsgcUIRect](TsgcUIRect.md) |
| `double PlotX(double X, double Y, bool aAlways)` | `double` |
| `void RemoveListener(TsgcChartNotifyEvent aEvent)` | `void` |
| `void RemoveOverlayListener(TsgcChartNotifyEvent aEvent)` | `void` |
| `void Render(TsgcUICanvas aCanvas, TsgcUIRect aRect, bool aInteractive)` | `void` |
| `void RenderContent(TsgcUICanvas aCanvas, TsgcUIRect aRect)` | `void` |
| `void RenderOverlay(TsgcUICanvas aCanvas, bool aInteractive)` | `void` |
| `TsgcChartSeries Series(int Index)` | `TsgcChartSeries` |
| `TsgcUIRect SeriesAreaRect(TsgcChartSeries aSeries)` | [TsgcUIRect](TsgcUIRect.md) |
| `TsgcUIRect SeriesPlotRect(TsgcChartSeries aSeries)` | [TsgcUIRect](TsgcUIRect.md) |
| `int SplitterAt(double X, double Y)` | `int` |

