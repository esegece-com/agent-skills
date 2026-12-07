# TsgcChartBuffer

kind: class
unit: sgcCharts_Buffer

## Properties

| Delphi | Type |
| --- | --- |
| `X[aIndex: Integer]: Double (read-only)` | `Double` |
| `Y[aIndex: Integer]: Double (read-only)` | `Double` |
| `Extra[aColumn, aIndex: Integer]: Double (read-only)` | `Double` |
| `ExtraCount: Integer (read-only)` | `Integer` |
| `Gaps: Boolean (read-only)` | `Boolean` |
| `Capacity: Integer` | `Integer` |
| `Count: Integer (read-only)` | `Integer` |
| `Mode: TsgcChartBufferMode` | [TsgcChartBufferMode](./TsgcChartBufferMode.md) |
| `Monotonic: Boolean (read-only)` | `Boolean` |

## Methods

```pascal
procedure Append(const aX, aY: Double);
procedure AppendValues(const aX, aY: Double; const aExtra: array of Double);
procedure AppendBatch(const aX, aY: array of Double);
function First(out aX, aY: Double): Boolean;
function Last(out aX, aY: Double): Boolean;
procedure Snapshot(var aSnap: TsgcChartBufferSnapshot);
procedure SnapshotRange(const aXMin, aXMax: Double; var aSnap: TsgcChartBufferSnapshot);
constructor CreateColumns(aColumns, aCapacity: Integer; aMode: TsgcChartBufferMode);
procedure Lock;
procedure Unlock;
procedure Clear;
```

