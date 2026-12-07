# TsgcChartSunburstLayout

kind: class
unit: sgcCharts_SunburstLayout

## Properties

| Delphi | Type |
| --- | --- |
| `Count: Integer (read-only)` | `Integer` |
| `Slices[aIndex: Integer]: TsgcChartSunburstSlice (read-only)` | [TsgcChartSunburstSlice](./TsgcChartSunburstSlice.md) |
| `Hierarchy: TsgcChartHierarchy (read-only)` | [TsgcChartHierarchy](./TsgcChartHierarchy.md) |
| `Root: Integer (read-only)` | `Integer` |
| `RingCount: Integer (read-only)` | `Integer` |
| `RingWidth: Double (read-only)` | `Double` |
| `CenterX: Double (read-only)` | `Double` |
| `CenterY: Double (read-only)` | `Double` |
| `Radius: Double (read-only)` | `Double` |
| `HoleRadius: Double (read-only)` | `Double` |
| `CenterRadius: Double (read-only)` | `Double` |
| `DrawnCount: Integer (read-only)` | `Integer` |
| `DrawnNodes[aIndex: Integer]: Integer (read-only)` | `Integer` |
| `PathDelimiter: Char` | `Char` |
| `MaxDepth: Integer` | `Integer` |
| `InnerRadiusPercent: Double` | `Double` |
| `DrillPath: string` | `string` |
| `Scale: Double` | `Double` |

## Methods

```pascal
procedure Build(const aTexts: array of string; const aValues: array of Double; aCount: Integer);
procedure Arrange(const aRect: TsgcUIRect);
function HitTest(X, Y: Double): Integer;
function FindPath(const aPath: string): Integer;
procedure LabelPoint(aNode: Integer; out X, Y: Double);
function LabelFits(aNode: Integer; aWidth, aHeight: Double): Boolean;
```

