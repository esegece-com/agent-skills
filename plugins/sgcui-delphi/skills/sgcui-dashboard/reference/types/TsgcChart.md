# TsgcChart

kind: class
unit: sgcCharts_Chart

## Properties

| Delphi | Type |
| --- | --- |
| `ContentRect: TsgcUIRect (read-only)` | `TsgcUIRect` |
| `ContentScale: Double (read-only)` | `Double` |
| `PlotRect: TsgcUIRect (read-only)` | `TsgcUIRect` |
| `AreaCount: Integer (read-only)` | `Integer` |
| `LegendRect: TsgcUIRect (read-only)` | `TsgcUIRect` |
| `TitleRect: TsgcUIRect (read-only)` | `TsgcUIRect` |
| `LegendEntryCount: Integer (read-only)` | `Integer` |
| `LegendHiddenCount: Integer (read-only)` | `Integer` |
| `FormatSettings: TFormatSettings` | `TFormatSettings` |
| `Scale: Double` | `Double` |
| `SeriesCount: Integer (read-only)` | `Integer` |
| `Series[Index: Integer]: TsgcChartSeries (read-only)` | `TsgcChartSeries` |
| `Theme: TsgcUITheme` | `TsgcUITheme` |
| `Axes: TsgcChartAxes` | `TsgcChartAxes` |
| `Panes: TsgcChartPanes` | `TsgcChartPanes` |
| `Drawings: TsgcChartDrawings` | `TsgcChartDrawings` |
| `Annotations: TsgcChartAnnotations` | `TsgcChartAnnotations` |
| `RangeSelector: TsgcChartRangeSelector` | `TsgcChartRangeSelector` |
| `Title: TsgcChartTitle` | `TsgcChartTitle` |
| `Subtitle: TsgcChartTitle` | `TsgcChartTitle` |
| `Legend: TsgcChartLegend` | `TsgcChartLegend` |
| `Margins: TsgcChartMargins` | `TsgcChartMargins` |
| `BackgroundColor: TsgcUIColor` | `TsgcUIColor` |
| `PlotBackgroundColor: TsgcUIColor` | `TsgcUIColor` |
| `Palette: TsgcChartPalette` | `TsgcChartPalette` |
| `MaxFPS: Integer` | `Integer` |
| `TimeWindow: Double` | `Double` |
| `MirrorPlot: Boolean` | `Boolean` |
| `Interaction: TsgcChartInteraction` | `TsgcChartInteraction` |

## Events

| Delphi | Type |
| --- | --- |
| `OnCrosshairMove: TsgcChartHitEvent` | `TsgcChartHitEvent` |
| `OnSeriesClick: TsgcChartHitEvent` | `TsgcChartHitEvent` |
| `OnZoom: TNotifyEvent` | `TNotifyEvent` |
| `OnRangeChange: TsgcChartRangeChangeEvent` | `TsgcChartRangeChangeEvent` |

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

