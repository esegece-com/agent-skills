# TsgcChartAggregator

namespace: esegece.sgcCharts
assembly: esegece.sgcCharts
host: none (model, shared by every host)
delphi: TsgcChartAggregator (unit sgcCharts_Aggregator)

Add `using esegece.sgcCharts;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `int DroppedCount { get; }` | `int` |
| `bool FillGaps { get; set; }` | `bool` |
| `TsgcChartAggregatorInterval Interval { get; set; }` | [TsgcChartAggregatorInterval](../types/TsgcChartAggregatorInterval.md) |
| `TsgcChartSeries_OHLCBase Series { get; set; }` | [TsgcChartSeries_OHLCBase](../types/TsgcChartSeries_OHLCBase.md) |
| `int SessionAlign { get; set; }` | `int` |

## Methods

| Method | Returns |
| --- | --- |
| `void AddTrade(double aTime, double aPrice, double aQty)` | `void` |
| `double BucketStart(double aTime)` | `double` |
| `void Dispose()` | `void` |
| `void Reset()` | `void` |

