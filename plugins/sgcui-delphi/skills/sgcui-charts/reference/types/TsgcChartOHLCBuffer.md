# TsgcChartOHLCBuffer

kind: class
unit: sgcCharts_Buffer

## Properties

| Delphi | Type |
| --- | --- |
| `X[aIndex: Integer]: Double (read-only)` | `Double` |
| `Open[aIndex: Integer]: Double (read-only)` | `Double` |
| `High[aIndex: Integer]: Double (read-only)` | `Double` |
| `Low[aIndex: Integer]: Double (read-only)` | `Double` |
| `Close[aIndex: Integer]: Double (read-only)` | `Double` |
| `Volume[aIndex: Integer]: Double (read-only)` | `Double` |
| `Capacity: Integer` | `Integer` |
| `Count: Integer (read-only)` | `Integer` |
| `Mode: TsgcChartBufferMode` | [TsgcChartBufferMode](./TsgcChartBufferMode.md) |
| `Monotonic: Boolean (read-only)` | `Boolean` |

## Methods

```pascal
procedure Append(const aX, aOpen, aHigh, aLow, aClose: Double; const aVolume: Double = 0);
procedure AppendBatch(const aX, aOpen, aHigh, aLow, aClose, aVolume: array of Double);
function First(out aX, aOpen, aHigh, aLow, aClose, aVolume: Double) : Boolean;
function Last(out aX, aOpen, aHigh, aLow, aClose, aVolume: Double): Boolean;
function UpdateLast(const aX, aOpen, aHigh, aLow, aClose, aVolume: Double): Boolean;
procedure Snapshot(var aSnap: TsgcChartOHLCSnapshot);
procedure SnapshotRange(const aXMin, aXMax: Double; var aSnap: TsgcChartOHLCSnapshot);
constructor CreateColumns(aColumns, aCapacity: Integer; aMode: TsgcChartBufferMode);
procedure Lock;
procedure Unlock;
procedure Clear;
```

