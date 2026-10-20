# TsgcChart

unit: sgcCharts_Chart

Add `sgcCharts_Chart` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `ContentRect: TsgcUIRect (read-only)` | [TsgcUIRect](../types/TsgcUIRect.md) | `__property TsgcUIRect ContentRect /* read-only */;` |
| `ContentScale: Double (read-only)` | `Double` | `__property double ContentScale /* read-only */;` |
| `PlotRect: TsgcUIRect (read-only)` | [TsgcUIRect](../types/TsgcUIRect.md) | `__property TsgcUIRect PlotRect /* read-only */;` |
| `AreaCount: Integer (read-only)` | `Integer` | `__property int AreaCount /* read-only */;` |
| `LegendRect: TsgcUIRect (read-only)` | [TsgcUIRect](../types/TsgcUIRect.md) | `__property TsgcUIRect LegendRect /* read-only */;` |
| `TitleRect: TsgcUIRect (read-only)` | [TsgcUIRect](../types/TsgcUIRect.md) | `__property TsgcUIRect TitleRect /* read-only */;` |
| `Scale: Double` | `Double` | `__property double Scale;` |
| `SeriesCount: Integer (read-only)` | `Integer` | `__property int SeriesCount /* read-only */;` |
| `Series[Index: Integer]: TsgcChartSeries (read-only)` | [TsgcChartSeries](../types/TsgcChartSeries.md) | `__property TsgcChartSeries * Series[Index: Integer] /* read-only */;` |
| `Theme: TsgcUITheme` | [TsgcUITheme](../types/TsgcUITheme.md) | `__property TsgcUITheme Theme;` |
| `Axes: TsgcChartAxes` | [TsgcChartAxes](../types/TsgcChartAxes.md) | `__property TsgcChartAxes * Axes;` |
| `Panes: TsgcChartPanes` | [TsgcChartPanes](../types/TsgcChartPanes.md) | `__property TsgcChartPanes * Panes;` |
| `Drawings: TsgcChartDrawings` | [TsgcChartDrawings](../types/TsgcChartDrawings.md) | `__property TsgcChartDrawings * Drawings;` |
| `Annotations: TsgcChartAnnotations` | [TsgcChartAnnotations](../types/TsgcChartAnnotations.md) | `__property TsgcChartAnnotations * Annotations;` |
| `Title: TsgcChartTitle` | [TsgcChartTitle](../types/TsgcChartTitle.md) | `__property TsgcChartTitle * Title;` |
| `Subtitle: TsgcChartTitle` | [TsgcChartTitle](../types/TsgcChartTitle.md) | `__property TsgcChartTitle * Subtitle;` |
| `Legend: TsgcChartLegend` | [TsgcChartLegend](../types/TsgcChartLegend.md) | `__property TsgcChartLegend * Legend;` |
| `Margins: TsgcChartMargins` | [TsgcChartMargins](../types/TsgcChartMargins.md) | `__property TsgcChartMargins * Margins;` |
| `BackgroundColor: TsgcUIColor` | `TsgcUIColor` | `__property TsgcUIColor BackgroundColor;` |
| `PlotBackgroundColor: TsgcUIColor` | `TsgcUIColor` | `__property TsgcUIColor PlotBackgroundColor;` |
| `Palette: TsgcChartPalette` | [TsgcChartPalette](../types/TsgcChartPalette.md) | `__property TsgcChartPalette * Palette;` |
| `MaxFPS: Integer` | `Integer` | `__property int MaxFPS;` |
| `TimeWindow: Double` | `Double` | `__property double TimeWindow;` |
| `MirrorPlot: Boolean` | `Boolean` | `__property bool MirrorPlot;` |
| `Interaction: TsgcChartInteraction` | [TsgcChartInteraction](../types/TsgcChartInteraction.md) | `__property TsgcChartInteraction * Interaction;` |

## Events

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `OnCrosshairMove: TsgcChartHitEvent` | [TsgcChartHitEvent](../types/TsgcChartHitEvent.md) | `__property TsgcChartHitEvent OnCrosshairMove;` |
| `OnSeriesClick: TsgcChartHitEvent` | [TsgcChartHitEvent](../types/TsgcChartHitEvent.md) | `__property TsgcChartHitEvent OnSeriesClick;` |
| `OnZoom: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnZoom;` |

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
```

