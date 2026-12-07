# TsgcChartSparkline

kind: class
unit: sgcCharts_Sparkline

## Properties

| Delphi | Type |
| --- | --- |
| `Count: Integer (read-only)` | `Integer` |
| `Values[Index: Integer]: Double` | `Double` |
| `HoverIndex: Integer` | `Integer` |
| `Kind: TsgcChartSparklineKind` | [TsgcChartSparklineKind](./TsgcChartSparklineKind.md) |
| `Markers: TsgcChartSparklineMarkers` | `TsgcChartSparklineMarkers` |
| `Theme: TsgcUITheme` | [TsgcUITheme](./TsgcUITheme.md) |
| `AutoMin: Boolean` | `Boolean` |
| `AutoMax: Boolean` | `Boolean` |
| `MinValue: Double` | `Double` |
| `MaxValue: Double` | `Double` |
| `ShowBand: Boolean` | `Boolean` |
| `BandLow: Double` | `Double` |
| `BandHigh: Double` | `Double` |
| `ShowReferenceLine: Boolean` | `Boolean` |
| `ReferenceValue: Double` | `Double` |
| `LineWidth: Double` | `Double` |
| `LineColor: TsgcUIColor` | `TsgcUIColor` |
| `NegativeColor: TsgcUIColor` | `TsgcUIColor` |
| `MarkerColor: TsgcUIColor` | `TsgcUIColor` |
| `HighColor: TsgcUIColor` | `TsgcUIColor` |
| `LowColor: TsgcUIColor` | `TsgcUIColor` |
| `BackgroundColor: TsgcUIColor` | `TsgcUIColor` |
| `BandColor: TsgcUIColor` | `TsgcUIColor` |
| `ReferenceLineColor: TsgcUIColor` | `TsgcUIColor` |
| `ShowTooltips: Boolean` | `Boolean` |
| `ValueFormat: string` | `string` |

## Events

| Delphi | Type |
| --- | --- |
| `OnChange: TNotifyEvent` | `TNotifyEvent` |

## Methods

```pascal
procedure Assign(Source: TPersistent);
procedure BeginUpdate;
procedure EndUpdate;
procedure AddValue(aValue: Double);
procedure SetValues(const aValues: array of Double);
procedure Clear;
class function IsValidValue(aValue: Double): Boolean;
function Range(out aMin, aMax: Double): Boolean;
function ResolvedLineColor: TsgcUIColor;
function ResolvedNegativeColor: TsgcUIColor;
function ResolvedBackgroundColor: TsgcUIColor;
procedure Render(aCanvas: TsgcUICanvas; aWidth, aHeight: Integer; aScale: Double);
procedure RenderOverlay(aCanvas: TsgcUICanvas; aScale: Double);
function HitTest(aX, aY: Double): Integer;
function PointPosition(aIndex: Integer; out aX, aY: Double): Boolean;
function TooltipText(aIndex: Integer): string;
```

