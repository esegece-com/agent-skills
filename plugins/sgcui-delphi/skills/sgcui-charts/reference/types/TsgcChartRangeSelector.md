# TsgcChartRangeSelector

kind: class
unit: sgcCharts_RangeSelector

## Properties

| Delphi | Type |
| --- | --- |
| `Dragging: Boolean (read-only)` | `Boolean` |
| `StripRect: TsgcUIRect (read-only)` | [TsgcUIRect](./TsgcUIRect.md) |
| `WindowRect: TsgcUIRect (read-only)` | [TsgcUIRect](./TsgcUIRect.md) |
| `HasData: Boolean (read-only)` | `Boolean` |
| `Visible: Boolean` | `Boolean` |
| `Height: Integer` | `Integer` |
| `Axis: string` | `string` |
| `SeriesMode: TsgcChartRangeSeriesMode` | [TsgcChartRangeSeriesMode](./TsgcChartRangeSeriesMode.md) |
| `Series: TStrings` | `TStrings` |
| `WindowColor: TsgcUIColor` | `TsgcUIColor` |
| `MaskOpacity: Integer` | `Integer` |
| `FollowLatest: Boolean` | `Boolean` |
| `MinWindow: Double` | `Double` |

## Events

| Delphi | Type |
| --- | --- |
| `OnChange: TNotifyEvent` | `TNotifyEvent` |

## Methods

```pascal
procedure Assign(Source: TPersistent);
function ResolveAxis: TsgcChartAxis;
procedure Prepare;
procedure Reserve(var aInner: TsgcUIRect; aScale: Double);
procedure Draw(aCanvas: TsgcUICanvas; const aPlot: TsgcUIRect; aScale: Double);
function HitTest(X, Y: Double): TsgcChartRangeHit;
function BeginDrag(X, Y: Double): Boolean;
procedure DragTo(X: Double);
procedure EndDrag;
procedure SetWindow(aMin, aMax: Double);
function ValueToPixel(aValue: Double): Double;
function PixelToValue(aPixel: Double): Double;
```

