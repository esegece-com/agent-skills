# TsgcChartAggregator

kind: class
unit: sgcCharts_Aggregator

## Properties

| Delphi | Type |
| --- | --- |
| `DroppedCount: Integer (read-only)` | `Integer` |
| `Series: TsgcChartSeries_OHLCBase` | [TsgcChartSeries_OHLCBase](./TsgcChartSeries_OHLCBase.md) |
| `Interval: TsgcChartAggregatorInterval` | [TsgcChartAggregatorInterval](./TsgcChartAggregatorInterval.md) |
| `SessionAlign: Integer` | `Integer` |
| `FillGaps: Boolean` | `Boolean` |

## Methods

```pascal
procedure AddTrade(aTime: TDateTime; aPrice, aQty: Double);
procedure Reset;
function BucketStart(aTime: TDateTime): TDateTime;
```

