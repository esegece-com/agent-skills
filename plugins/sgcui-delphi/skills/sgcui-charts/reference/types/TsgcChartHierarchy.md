# TsgcChartHierarchy

kind: class
unit: sgcCharts_Hierarchy

## Properties

| Delphi | Type |
| --- | --- |
| `Count: Integer (read-only)` | `Integer` |
| `Nodes[aIndex: Integer]: TsgcChartHierarchyNode (read-only)` | `TsgcChartHierarchyNode` |
| `PathDelimiter: Char` | `Char` |

## Methods

```pascal
function Build(const aTexts: array of string; const aValues: array of Double; aCount: Integer): Boolean;
procedure Sort;
function FindPath(const aPath: string): Integer;
function FindDeepest(const aPath: string): Integer;
function DrillRoot(const aPath: string): Integer;
function DrillTarget(aRoot, aNode: Integer): Integer;
function PathTo(aNode: Integer; var aNodes: TsgcChartHierarchyIntegerArray): Integer;
function Child(aNode, aIndex: Integer): Integer;
function NodeParent(aIndex: Integer): Integer;
function NodeDepth(aIndex: Integer): Integer;
function NodeItem(aIndex: Integer): Integer;
function NodeValue(aIndex: Integer): Double;
function NodeChildCount(aIndex: Integer): Integer;
function NodeFirstChild(aIndex: Integer): Integer;
function NodeName(aIndex: Integer): string;
function NodePath(aIndex: Integer): string;
```

