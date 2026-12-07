# TsgcChartTreemapLayout

kind: class
unit: sgcCharts_TreemapLayout

## Properties

| Delphi | Type |
| --- | --- |
| `Count: Integer (read-only)` | `Integer` |
| `Nodes[aIndex: Integer]: TsgcChartTreemapNode (read-only)` | [TsgcChartTreemapNode](./TsgcChartTreemapNode.md) |
| `Root: Integer (read-only)` | `Integer` |
| `Hierarchy: TsgcChartHierarchy (read-only)` | [TsgcChartHierarchy](./TsgcChartHierarchy.md) |
| `CrumbCount: Integer (read-only)` | `Integer` |
| `Crumbs[aIndex: Integer]: Integer (read-only)` | `Integer` |
| `BreadcrumbRect: TsgcUIRect (read-only)` | [TsgcUIRect](./TsgcUIRect.md) |
| `DrawnCount: Integer (read-only)` | `Integer` |
| `DrawnNodes[aIndex: Integer]: Integer (read-only)` | `Integer` |
| `PathDelimiter: Char` | `Char` |
| `MaxDepth: Integer` | `Integer` |
| `StableLayout: Boolean` | `Boolean` |
| `DrillPath: string` | `string` |
| `MinLabelWidth: Double` | `Double` |
| `Scale: Double` | `Double` |

## Methods

```pascal
procedure Build(const aTexts: array of string; const aValues: array of Double; aCount: Integer);
procedure Arrange(const aRect: TsgcUIRect; aLineHeight: Double);
function HitTest(X, Y: Double): Integer;
function FindPath(const aPath: string): Integer;
function Child(aNode, aIndex: Integer): Integer;
function DrillTarget(aNode: Integer): Integer;
procedure SetLevel(aLevel: Integer; aPadding: Double; aShowHeader: Boolean);
procedure ClearLevels;
function LevelPadding(aLevel: Integer): Double;
function LevelHeader(aLevel: Integer): Boolean;
```

