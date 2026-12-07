# TsgcChartInteraction

namespace: esegece.sgcCharts
assembly: esegece.sgcCharts

## Overview

**Unit:** sgcCharts_Interaction

**TsgcChartInteraction** is the input API of a TsgcChart: a `TPersistent`, framework free, that turns raw mouse, wheel and gesture calls into crosshair readouts, point clicks, zoom, pan and, in the financial edition, drawing tool and pane splitter behaviour. It carries no dependency on VCL, FMX or any windowing API; a view forwards whatever it receives from its own input events (a TsgcVCLChart, a TsgcFMXChart, or a custom host loop) as chart pixel coordinates, the same device pixel space as the rectangle given to **TsgcChart.Render**. Every chart owns exactly one interaction instance, created in its constructor and exposed as **TsgcChart.Interaction**; applications configure it there instead of creating one of their own.

### HitTest and TsgcChartHitInfo

**HitTest** reports what a chart pixel position falls on, using the plot rectangle computed by the last **TsgcChart.Render**; it changes nothing and is safe to call at any time, including outside of **MouseMove**, **MouseDown** or **MouseUp**. It returns a **TsgcChartHitInfo** record with these fields:

| Field | Type | Description |
| --- | --- | --- |
| Area | TsgcChartHitArea | The part of the chart under the position: `chaNone`, `chaPlot`, `chaAxis`, `chaLegend` or `chaTitle`. |
| Axis | TsgcChartAxis | The axis under the position when **Area** is `chaAxis`. |
| Series | TComponent | The **TsgcChartSeries** of the nearest point, nil when none. Declared as TComponent because TsgcChartInteraction is compiled before TsgcChart and the series types. |
| SeriesIndex | Integer | Index of **Series** in the chart, -1 when none. |
| Index | Integer | Logical buffer index of the point, 0 is the oldest, -1 when none. |
| XValue, YValue | Double | Values of the point. **YValue** is the Close of a candle. |
| IsOHLC | Boolean | True when the point comes from an OHLC or candlestick series. |
| Open, High, Low, Close | Double | Set only when **IsOHLC** is True. |
| PixelX, PixelY | Double | Position of the point in chart pixels. |
| Distance | Double | Pixel distance between the queried position and the point; 0 inside a bar or a candle. |
| CursorX, CursorY | Double | The queried position, as given to **HitTest**. |
| SubIndex | Integer | Item of the series under the position: a slice, a radar point, a heatmap cell, a treemap depth or a funnel stage; -1 when none. |
| ZValue | Double | Third value of the item (the heatmap cell value), NaN when none. |
| Percent | Double | Share of the item in its series (pie, funnel, treemap), NaN when none. |
| Text | string | Category text of the item (slice, spoke, cells, node path or stage), empty when none. |

**TsgcChart.OnSeriesClick** only fires when **Distance** is within a small click radius of the point; a click that lands on empty plot area still calls **HitTest** internally but does not raise the event.

### Auto-scroll

A chart with a non-zero **TsgcChart.TimeWindow** normally keeps its horizontal axis showing the newest data. Zooming or panning the horizontal axes freezes that behaviour so the zoomed range stays on screen while new data keeps arriving; **Paused** reports True while this is in effect. There is no separate pause or resume method: **TsgcChart.Render** calls **CheckAutoScroll** on every render, and once **AutoScrollResumeDelay** milliseconds have passed with no interaction, the horizontal zoom is reset and the time window scrolls again; **AutoScrollResumeDelay** set to 0 disables the automatic resume, leaving **ResetZoom** as the only way back. No timer is involved, the check happens at render time only.

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `int AutoScrollResumeDelay { get; set; }` | `int` | Milliseconds without interaction before a horizontal zoom is reset and a **TsgcChart.TimeWindow** scrolls again; 0 means never resume automatically. Default 3000. See Auto-scroll. |
| `bool BoxZoom { get; set; }` | `bool` | A left drag draws a rubber band and zooms to it. Default True. Ctrl + left drag always pans instead, and a right or middle drag pans regardless of this property. |
| `TsgcChart Chart { get; }` | `TsgcChart` | The chart this interaction is attached to. |
| `bool Crosshair { get; set; }` | `bool` | Paints the crosshair and axis readouts while hovering the plot. Default True. |
| `uint CrosshairColor { get; set; }` | `uint` | 0 (the default) uses the theme colour. |
| `TsgcChartDragMode DragMode { get; }` | [TsgcChartDragMode](TsgcChartDragMode.md) | `cdmNone`, `cdmBox`, `cdmPan`, or, in the financial edition, `cdmSplitter` (a pane splitter is dragged, see Panes), `cdmDrawCreate` or `cdmDrawMove` (a drawing or one of its anchors is dragged), or `cdmRange` (the window of the range selector or one of its edges is dragged). |
| `bool Dragging { get; }` | `bool` | True while a box zoom, pan, splitter or drawing drag is in progress. |
| `TsgcChartDrawingTool DrawingTool { get; set; }` | [TsgcChartDrawingTool](TsgcChartDrawingTool.md) | Financial edition only. `cdtNone` (the default) lets a left press select and drag an existing drawing; any other value (`cdtTrendLine`, `cdtHorizontalLine`, `cdtVerticalLine`, `cdtRectangle`, `cdtFibonacci`) makes the next left drag in the plot create a drawing of that kind (press = first anchor, release = second anchor), after which the property goes back to `cdtNone`. |
| `int FocusedPoint { get; }` | `int` | |
| `int FocusedSeries { get; }` | `int` | |
| `TsgcChartNotifyEvent OnFocusChange { get; set; }` | [TsgcChartNotifyEvent](TsgcChartNotifyEvent.md) | |
| `bool Pan { get; set; }` | `bool` | Enables panning by drag. Default True. |
| `bool Paused { get; }` | `bool` | True while the auto-scroll is paused by a zoom or a pan. See Auto-scroll. |
| `bool SnapToPoint { get; set; }` | `bool` | The crosshair jumps to the nearest point: nearest in X, then nearest in Y among the series at that X (else nearest in pixel distance when False). Default True. |
| `bool Tooltip { get; set; }` | `bool` | Shows the tooltip of the nearest point while hovering. Default True. **TsgcChart.OnTooltipText** can change or hide the text, see Tooltip text. |
| `bool WheelZoom { get; set; }` | `bool` | The wheel zooms around the cursor; Shift + wheel pans horizontally instead. Default True. |
| `TsgcChartZoomMode ZoomMode { get; set; }` | [TsgcChartZoomMode](TsgcChartZoomMode.md) | `czmNone`, `czmX`, `czmY` or `czmXY`: which axes zoom and pan act on. Default `czmX`. |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `void Assign(object Source)` | `void` | |
| `bool CheckAutoScroll()` | `bool` | Called by **TsgcChart.Render** before the ranges are calculated. Resets the horizontal zoom once **AutoScrollResumeDelay** has elapsed since the last interaction; True when it did. See Auto-scroll. |
| `void ClearFocus()` | `void` | |
| `bool DeleteSelectedDrawing()` | `bool` | Financial edition only. Removes the selected drawing of **TsgcChart.Drawings** unless it is Locked; a view calls it for the Delete key. True when a drawing was removed. |
| `void DoubleClick(double X, double Y)` | `void` | Feeds a double click, in chart pixels. Calls **ResetZoom**. |
| `void DrawOverlay(TsgcUICanvas aCanvas, TsgcUIRect aRect, double aScale, bool aInteractive)` | `void` | Called by **TsgcChart.Render** after the chart content. Paints the crosshair, tooltip and rubber band inside **aRect** of **aCanvas**. |
| `void Gesture(TsgcChartGestureKind aKind, double aCenterX, double aCenterY, double aFactorOrDX, double aDY)` | `void` | Feeds a touch gesture. For `cgZoom`, **aFactorOrDX** is the pinch scale (greater than 1 zooms in) around **aCenterX, aCenterY**; for `cgPan`, **aFactorOrDX** and **aDY** are the finger movement in pixels. |
| `TsgcChartHitInfo HitTest(double X, double Y)` | [TsgcChartHitInfo](TsgcChartHitInfo.md) | What is under a chart pixel position after the last **TsgcChart.Render**, with no side effect. See HitTest and TsgcChartHitInfo. |
| `void MouseDown(double X, double Y, TsgcChartMouseButton aButton, TsgcChartShiftState aShift)` | `void` | Feeds a button press. **aButton** is `cmbLeft`, `cmbRight` or `cmbMiddle`; **aShift** is a set of `cskShift`, `cskCtrl`, `cskAlt`. Starts a box zoom, pan, splitter drag or drawing drag depending on the properties above. |
| `void MouseLeave()` | `void` | Feeds the pointer leaving the control, hiding the crosshair and tooltip. |
| `void MouseMove(double X, double Y)` | `void` | Feeds a pointer move, in chart pixels. Updates the crosshair, continues a drag in progress, or raises **TsgcChart.OnCrosshairMove** when idle over the plot. |
| `void MouseUp(double X, double Y, TsgcChartMouseButton aButton, TsgcChartShiftState aShift)` | `void` | Feeds a button release. Completes the drag started by **MouseDown**, or, when the pointer never moved past the drag threshold, resolves a click and raises **TsgcChart.OnSeriesClick**. |
| `void MouseWheel(double X, double Y, int aDelta, TsgcChartShiftState aShift)` | `void` | Feeds a wheel notch. **aDelta** is 120 per notch, positive away from the user (zoom in). |
| `bool MoveFocus(int aSeriesDelta, int aPointDelta)` | `bool` | |
| `void ResetZoom()` | `void` | Resets the zoom of every axis and resumes the auto-scroll. |
| `bool SetFocusedPoint(int aSeries, int aPoint)` | `bool` | |

