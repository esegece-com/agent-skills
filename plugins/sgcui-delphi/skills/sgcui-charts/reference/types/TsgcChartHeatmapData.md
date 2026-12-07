# TsgcChartHeatmapData

kind: class
unit: sgcCharts_HeatmapData

## Properties

| Delphi | Type |
| --- | --- |
| `Capacity: Integer` | `Integer` |
| `LineCount: Integer (read-only)` | `Integer` |
| `CellCount: Integer (read-only)` | `Integer` |
| `Cells[aLine, aCell: Integer]: Double` | `Double` |
| `Monotonic: Boolean (read-only)` | `Boolean` |
| `Orientation: TsgcChartHeatmapOrientation` | [TsgcChartHeatmapOrientation](./TsgcChartHeatmapOrientation.md) |
| `Version: Cardinal (read-only)` | `Cardinal` |

## Methods

```pascal
procedure Lock;
procedure Unlock;
procedure BeginUpdate;
procedure EndUpdate;
procedure Clear;
procedure SetSize(aLines, aCells: Integer);
procedure AppendLine(const aValues: array of Double);
procedure AppendLine(const aKey: Double; const aValues: array of Double);
procedure SetLineLabels(const aLabels: array of string);
procedure SetLineLabels(aLabels: TStrings);
procedure SetCellLabels(const aLabels: array of string);
procedure SetCellLabels(aLabels: TStrings);
function GetSnapshot(var aSnap: TsgcChartHeatmapSnapshot): Boolean;
```

