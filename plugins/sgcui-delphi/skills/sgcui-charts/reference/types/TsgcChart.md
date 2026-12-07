# TsgcChart

kind: class
unit: sgcCharts_Chart

## Properties

| Delphi | Type |
| --- | --- |
| `ContentRect: TsgcUIRect (read-only)` | [TsgcUIRect](./TsgcUIRect.md) |
| `ContentScale: Double (read-only)` | `Double` |
| `PlotRect: TsgcUIRect (read-only)` | [TsgcUIRect](./TsgcUIRect.md) |
| `AreaCount: Integer (read-only)` | `Integer` |
| `LegendRect: TsgcUIRect (read-only)` | [TsgcUIRect](./TsgcUIRect.md) |
| `TitleRect: TsgcUIRect (read-only)` | [TsgcUIRect](./TsgcUIRect.md) |
| `LegendEntryCount: Integer (read-only)` | `Integer` |
| `LegendHiddenCount: Integer (read-only)` | `Integer` |
| `FormatSettings: TFormatSettings` | `TFormatSettings` |
| `Scale: Double` | `Double` |
| `SeriesCount: Integer (read-only)` | `Integer` |
| `Series[Index: Integer]: TsgcChartSeries (read-only)` | [TsgcChartSeries](./TsgcChartSeries.md) |
| `Theme: TsgcUITheme` | [TsgcUITheme](./TsgcUITheme.md) |
| `Axes: TsgcChartAxes` | [TsgcChartAxes](./TsgcChartAxes.md) |
| `Panes: TsgcChartPanes` | [TsgcChartPanes](./TsgcChartPanes.md) |
| `Drawings: TsgcChartDrawings` | [TsgcChartDrawings](./TsgcChartDrawings.md) |
| `Annotations: TsgcChartAnnotations` | [TsgcChartAnnotations](./TsgcChartAnnotations.md) |
| `RangeSelector: TsgcChartRangeSelector` | [TsgcChartRangeSelector](./TsgcChartRangeSelector.md) |
| `Title: TsgcChartTitle` | [TsgcChartTitle](./TsgcChartTitle.md) |
| `Subtitle: TsgcChartTitle` | [TsgcChartTitle](./TsgcChartTitle.md) |
| `Legend: TsgcChartLegend` | [TsgcChartLegend](./TsgcChartLegend.md) |
| `Margins: TsgcChartMargins` | [TsgcChartMargins](./TsgcChartMargins.md) |
| `BackgroundColor: TsgcUIColor` | `TsgcUIColor` |
| `PlotBackgroundColor: TsgcUIColor` | `TsgcUIColor` |
| `Palette: TsgcChartPalette` | [TsgcChartPalette](./TsgcChartPalette.md) |
| `MaxFPS: Integer` | `Integer` |
| `TimeWindow: Double` | `Double` |
| `MirrorPlot: Boolean` | `Boolean` |
| `Interaction: TsgcChartInteraction` | [TsgcChartInteraction](./TsgcChartInteraction.md) |

## Events

| Delphi | Type |
| --- | --- |
| `OnCrosshairMove: TsgcChartHitEvent` | [TsgcChartHitEvent](./TsgcChartHitEvent.md) |
| `OnSeriesClick: TsgcChartHitEvent` | [TsgcChartHitEvent](./TsgcChartHitEvent.md) |
| `OnZoom: TNotifyEvent` | `TNotifyEvent` |
| `OnRangeChange: TsgcChartRangeChangeEvent` | [TsgcChartRangeChangeEvent](./TsgcChartRangeChangeEvent.md) |

## Methods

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

