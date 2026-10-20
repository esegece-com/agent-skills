# TsgcChartAggregator

unit: sgcCharts_Aggregator

Add `sgcCharts_Aggregator` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `DroppedCount: Integer (read-only)` | `Integer` | `__property int DroppedCount /* read-only */;` |
| `Series: TsgcChartSeries_OHLCBase` | [TsgcChartSeries_OHLCBase](../types/TsgcChartSeries_OHLCBase.md) | `__property TsgcChartSeries_OHLCBase * Series;` |
| `Interval: TsgcChartAggregatorInterval` | [TsgcChartAggregatorInterval](../types/TsgcChartAggregatorInterval.md) | `__property TsgcChartAggregatorInterval Interval;` |
| `SessionAlign: Integer` | `Integer` | `__property int SessionAlign;` |
| `FillGaps: Boolean` | `Boolean` | `__property bool FillGaps;` |

## Methods

Delphi

```pascal
procedure AddTrade(aTime: TDateTime; aPrice, aQty: Double);
procedure Reset;
function BucketStart(aTime: TDateTime): TDateTime;
```

C++Builder

```cpp
void __fastcall AddTrade(System::TDateTime aTime, double aPrice, double aQty);
void __fastcall Reset();
System::TDateTime __fastcall BucketStart(System::TDateTime aTime);
```

