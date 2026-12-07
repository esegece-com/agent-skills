# TsgcChartAggregator

namespace: esegece.sgcCharts
assembly: esegece.sgcCharts
host: none (model, shared by every host)
delphi: TsgcChartAggregator (unit sgcCharts_Aggregator)

Add `using esegece.sgcCharts;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcCharts_Aggregator

**Registered and Trial editions only** (excluded from the Community edition; see Editions).

**TsgcChartAggregator** is a `TComponent` that builds the candles of **Series**, a candlestick or OHLC series, from a stream of trades: call **AddTrade(aTime, aPrice, aQty)** for every trade, aTime a UTC `TDateTime`. Every candle covers one **Interval** bucket and its X is the start of that bucket (the open time, the same convention as a Binance kline). A trade in the bucket of the candle being formed updates its high, low, close and volume in place; a trade in a later bucket seals that candle and appends a new one opened at the start of its own bucket, with **FillGaps** optionally inserting a flat candle for every empty bucket in between; a trade older than the forming candle is ignored and counted in **DroppedCount**. The first trade after creation, or after **Reset**, continues the newest candle of **Series** when that candle falls in the same bucket (history already loaded before the live trades start), and is dropped when the newest candle belongs to a later bucket.

Buckets are computed on whole milliseconds, aligned on UTC: seconds, minutes and hours align on the clock, days at 00:00, weeks on Monday 00:00 and months on the first day of the calendar month. **SessionAlign** shifts every boundary by a number of minutes, for sessions that do not start at 00:00 UTC.

### Feeding the aggregator

Binance trades are aggregated by a TsgcChartDataSource_Binance in four steps: drop a candlestick or OHLC series on the chart (a TsgcChartSeries_Volume in its own pane can show the volume of the candles); assign that series to **Series** and choose **Interval**; set the data source's `Stream` to `cbsTrade`; assign the aggregator to its `Aggregator` property. Every trade then reaches **AddTrade** with its time, price and quantity, so the candles carry the traded volume, and the trades are not plotted as a line. Any other feed calls **AddTrade** itself, from whichever thread produces the trades, as long as it is the thread **Series** is otherwise updated from.

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `int DroppedCount { get; }` | `int` | Number of trades ignored because they were older than the bucket of the forming candle. |
| `bool FillGaps { get; set; }` | `bool` | Inserts a flat candle (open = high = low = close = the previous close, volume 0) for every empty bucket between two trades. Default False. |
| `TsgcChartAggregatorInterval Interval { get; set; }` | [TsgcChartAggregatorInterval](../types/TsgcChartAggregatorInterval.md) | Bucket size: `cai1s`, `cai5s`, `cai15s`, `cai30s`, `cai1m`, `cai3m`, `cai5m`, `cai15m`, `cai30m`, `cai1h`, `cai2h`, `cai4h`, `cai6h`, `cai12h`, `cai1d`, `cai1w` or `cai1Month`. Default `cai1m`. Changing it forgets the forming candle. |
| `TsgcChartSeries_OHLCBase Series { get; set; }` | [TsgcChartSeries_OHLCBase](../types/TsgcChartSeries_OHLCBase.md) | The candle series that receives the candles. Changing it, or the series being freed, forgets the forming candle the same way **Reset** does. |
| `int SessionAlign { get; set; }` | `int` | Minutes added to every UTC boundary, 0 (the default) meaning plain UTC boundaries. Changing it forgets the forming candle. |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `void AddTrade(double aTime, double aPrice, double aQty)` | `void` | Feeds one trade. Updates **Series** the same way **AddOHLC** and **UpdateLastOHLC** would, so it must be called from the same thread those are called from. |
| `double BucketStart(double aTime)` | `double` | Start of the bucket aTime falls in, honouring **Interval** and **SessionAlign**. |
| `void Dispose()` | `void` | |
| `void Reset()` | `void` | Forgets the forming candle and clears **DroppedCount**. **Series** itself is not changed. |

