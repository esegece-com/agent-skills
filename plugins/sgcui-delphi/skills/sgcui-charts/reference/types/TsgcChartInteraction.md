# TsgcChartInteraction

kind: class
unit: sgcCharts_Interaction

## Properties

| Delphi | Type |
| --- | --- |
| `Paused: Boolean (read-only)` | `Boolean` |
| `Dragging: Boolean (read-only)` | `Boolean` |
| `DragMode: TsgcChartDragMode (read-only)` | `TsgcChartDragMode` |
| `Chart: TComponent (read-only)` | `TComponent` |
| `FocusedSeries: Integer (read-only)` | `Integer` |
| `FocusedPoint: Integer (read-only)` | `Integer` |
| `Crosshair: Boolean` | `Boolean` |
| `CrosshairColor: TsgcUIColor` | `TsgcUIColor` |
| `Tooltip: Boolean` | `Boolean` |
| `ZoomMode: TsgcChartZoomMode` | [TsgcChartZoomMode](./TsgcChartZoomMode.md) |
| `WheelZoom: Boolean` | `Boolean` |
| `BoxZoom: Boolean` | `Boolean` |
| `Pan: Boolean` | `Boolean` |
| `AutoScrollResumeDelay: Integer` | `Integer` |
| `SnapToPoint: Boolean` | `Boolean` |
| `DrawingTool: TsgcChartDrawingTool` | [TsgcChartDrawingTool](./TsgcChartDrawingTool.md) |

## Events

| Delphi | Type |
| --- | --- |
| `OnFocusChange: TNotifyEvent` | `TNotifyEvent` |

## Methods

```pascal
procedure Assign(Source: TPersistent);
procedure MouseMove(X, Y: Double);
procedure MouseDown(X, Y: Double; aButton: TsgcChartMouseButton; aShift: TsgcChartShiftState);
procedure MouseUp(X, Y: Double; aButton: TsgcChartMouseButton; aShift: TsgcChartShiftState);
procedure MouseWheel(X, Y: Double; aDelta: Integer; aShift: TsgcChartShiftState);
procedure MouseLeave;
procedure DoubleClick(X, Y: Double);
procedure Gesture(aKind: TsgcChartGestureKind; aCenterX, aCenterY, aFactorOrDX, aDY: Double);
procedure ResetZoom;
function DeleteSelectedDrawing: Boolean;
function HitTest(X, Y: Double): TsgcChartHitInfo;
function CheckAutoScroll: Boolean;
procedure DrawOverlay(aCanvas: TsgcUICanvas; const aRect: TsgcUIRect; aScale: Double; aInteractive: Boolean);
function MoveFocus(aSeriesDelta, aPointDelta: Integer): Boolean;
function SetFocusedPoint(aSeries, aPoint: Integer): Boolean;
procedure ClearFocus;
```

