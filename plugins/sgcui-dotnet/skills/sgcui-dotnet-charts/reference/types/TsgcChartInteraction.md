# TsgcChartInteraction

namespace: esegece.sgcCharts
assembly: esegece.sgcCharts

## Properties

| Property | Type |
| --- | --- |
| `int AutoScrollResumeDelay { get; set; }` | `int` |
| `bool BoxZoom { get; set; }` | `bool` |
| `TsgcChart Chart { get; }` | `TsgcChart` |
| `bool Crosshair { get; set; }` | `bool` |
| `uint CrosshairColor { get; set; }` | `uint` |
| `TsgcChartDragMode DragMode { get; }` | [TsgcChartDragMode](TsgcChartDragMode.md) |
| `bool Dragging { get; }` | `bool` |
| `TsgcChartDrawingTool DrawingTool { get; set; }` | [TsgcChartDrawingTool](TsgcChartDrawingTool.md) |
| `int FocusedPoint { get; }` | `int` |
| `int FocusedSeries { get; }` | `int` |
| `TsgcChartNotifyEvent OnFocusChange { get; set; }` | [TsgcChartNotifyEvent](TsgcChartNotifyEvent.md) |
| `bool Pan { get; set; }` | `bool` |
| `bool Paused { get; }` | `bool` |
| `bool SnapToPoint { get; set; }` | `bool` |
| `bool Tooltip { get; set; }` | `bool` |
| `bool WheelZoom { get; set; }` | `bool` |
| `TsgcChartZoomMode ZoomMode { get; set; }` | [TsgcChartZoomMode](TsgcChartZoomMode.md) |

## Methods

| Method | Returns |
| --- | --- |
| `void Assign(object Source)` | `void` |
| `bool CheckAutoScroll()` | `bool` |
| `void ClearFocus()` | `void` |
| `bool DeleteSelectedDrawing()` | `bool` |
| `void DoubleClick(double X, double Y)` | `void` |
| `void DrawOverlay(TsgcUICanvas aCanvas, TsgcUIRect aRect, double aScale, bool aInteractive)` | `void` |
| `void Gesture(TsgcChartGestureKind aKind, double aCenterX, double aCenterY, double aFactorOrDX, double aDY)` | `void` |
| `TsgcChartHitInfo HitTest(double X, double Y)` | [TsgcChartHitInfo](TsgcChartHitInfo.md) |
| `void MouseDown(double X, double Y, TsgcChartMouseButton aButton, TsgcChartShiftState aShift)` | `void` |
| `void MouseLeave()` | `void` |
| `void MouseMove(double X, double Y)` | `void` |
| `void MouseUp(double X, double Y, TsgcChartMouseButton aButton, TsgcChartShiftState aShift)` | `void` |
| `void MouseWheel(double X, double Y, int aDelta, TsgcChartShiftState aShift)` | `void` |
| `bool MoveFocus(int aSeriesDelta, int aPointDelta)` | `bool` |
| `void ResetZoom()` | `void` |
| `bool SetFocusedPoint(int aSeries, int aPoint)` | `bool` |

