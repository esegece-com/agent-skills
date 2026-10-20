# TsgcChartErrorBars

kind: class
unit: sgcCharts_Series

## Properties

| Delphi | Type |
| --- | --- |
| `Visible: Boolean` | `Boolean` |
| `Kind: TsgcChartErrorBarKind` | [TsgcChartErrorBarKind](./TsgcChartErrorBarKind.md) |
| `Value: Double` | `Double` |
| `Direction: TsgcChartErrorBarDirection` | [TsgcChartErrorBarDirection](./TsgcChartErrorBarDirection.md) |
| `Color: TsgcUIColor` | `TsgcUIColor` |
| `LineWidth: Double` | `Double` |
| `CapWidth: Integer` | `Integer` |

## Events

| Delphi | Type |
| --- | --- |
| `OnChange: TNotifyEvent` | `TNotifyEvent` |

## Methods

```pascal
procedure Assign(Source: TPersistent);
function GetExtents(const aX, aY, aStdDev: Double; out aPlus, aMinus: Double): Boolean;
procedure AddCustom(const aX, aPlus, aMinus: Double);
procedure ClearCustom;
function FindCustom(const aX: Double; out aPlus, aMinus: Double): Boolean;
```

