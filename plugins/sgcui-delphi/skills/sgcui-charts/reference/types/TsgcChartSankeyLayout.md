# TsgcChartSankeyLayout

kind: class
unit: sgcCharts_SankeyLayout

## Properties

| Delphi | Type |
| --- | --- |
| `NodeCount: Integer (read-only)` | `Integer` |
| `Nodes[aIndex: Integer]: TsgcChartSankeyLayoutNode (read-only)` | [TsgcChartSankeyLayoutNode](./TsgcChartSankeyLayoutNode.md) |
| `LinkCount: Integer (read-only)` | `Integer` |
| `Links[aIndex: Integer]: TsgcChartSankeyLayoutLink (read-only)` | [TsgcChartSankeyLayoutLink](./TsgcChartSankeyLayoutLink.md) |
| `NodeWidth: Double` | `Double` |
| `NodePadding: Double` | `Double` |
| `TextPad: Double` | `Double` |
| `Iterations: Integer` | `Integer` |
| `ColumnCount: Integer (read-only)` | `Integer` |
| `CycleCount: Integer (read-only)` | `Integer` |
| `ValueScale: Double (read-only)` | `Double` |
| `Arranged: Boolean (read-only)` | `Boolean` |

## Methods

```pascal
procedure Clear;
function AddNode(const aName: string; aItem: Integer): Integer;
function AddLink(const aSource, aTarget: string; aValue: Double; aItem: Integer): Integer;
function IndexOfNode(const aName: string): Integer;
procedure Arrange(const aRect: TsgcUIRect);
function ColumnNode(aColumn, aOrder: Integer): Integer;
function ColumnSize(aColumn: Integer): Integer;
function LinkBandAt(aLink: Integer; aX: Double; out aTop, aBottom: Double): Boolean;
function NodeAt(X, Y: Double): Integer;
function LinkAt(X, Y: Double): Integer;
```

