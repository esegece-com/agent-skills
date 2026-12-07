# TsgcChartDataSource_Binance

namespace: esegece.sgcCharts
assembly: esegece.sgcCharts.sgcWebSockets
host: none (model, shared by every host)
delphi: TsgcChartDataSource_Binance (unit sgcChartsWS_DataSource_Binance)

Add `using esegece.sgcCharts;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcChartsWS_DataSource_Binance

Chart data source fed by the sgcWebSockets Binance API client. The component descends from TsgcChartDataSource and inherits **Buffer**, **OHLCBuffer**, **Throttle** and the before-append and data-changed events (it does not use the inherited **Mapping**, since Binance message shapes are fixed per stream). See Bridge Overview for how the handler chaining works.

**Stream** selects what is charted: `cbsKLine` charts candles (into **OHLCBuffer**) built from kline/candlestick events for **Symbol** and **Interval**; `cbsTicker` and `cbsTrade` chart a value (into **Buffer**) from the matching ticker or trade stream for **Symbol**. **ClosedOnly**, when `cbsKLine` is used, charts only klines whose candle has closed rather than every in-progress update.

With `cbsTrade`, **OnTrade** reports every trade of **Symbol** with its time, price and quantity (the `q` field) before it is charted. In the financial edition, assign a TsgcChartAggregator to **Aggregator** to build candles from the trades: each trade then goes to `Aggregator.AddTrade(time, price, quantity)` instead of **Buffer**, so the candles of the aggregator's series carry the traded volume, the trades themselves are not plotted as a line and `OnBeforeAppend` does not fire for them. With **Aggregator** nil the trades are charted into **Buffer** as before.

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `TsgcWSAPI_Binance API { get; set; }` | `TsgcWSAPI_Binance` | The Binance API component whose client messages are hooked. |
| `bool Active { get; set; }` | `bool` | Installs or removes the hook on **API**'s client. |
| `TsgcChartAggregator Aggregator { get; set; }` | `TsgcChartAggregator` | Financial edition. With `Stream = cbsTrade`, every trade is passed to `Aggregator.AddTrade` with its time, price and quantity instead of being appended to **Buffer**. Cleared when the aggregator is freed. |
| `TsgcChartBuffer Buffer { get; set; }` | [TsgcChartBuffer](../types/TsgcChartBuffer.md) | |
| `bool ClosedOnly { get; set; }` | `bool` | With `Stream = cbsKLine`, charts only closed candles. |
| `TsgcWSBinanceChartIntervals Interval { get; set; }` | `TsgcWSBinanceChartIntervals` | Kline interval, used when `Stream = cbsKLine`. |
| `TsgcChartDataMapping Mapping { get; set; }` | [TsgcChartDataMapping](../types/TsgcChartDataMapping.md) | |
| `TsgcChartOHLCBuffer OHLCBuffer { get; set; }` | [TsgcChartOHLCBuffer](../types/TsgcChartOHLCBuffer.md) | |
| `TsgcChartBeforeAppendEvent OnBeforeAppend { get; set; }` | [TsgcChartBeforeAppendEvent](../types/TsgcChartBeforeAppendEvent.md) | |
| `TsgcChartBeforeAppendOHLCEvent OnBeforeAppendOHLC { get; set; }` | [TsgcChartBeforeAppendOHLCEvent](../types/TsgcChartBeforeAppendOHLCEvent.md) | |
| `TsgcChartNotifyEvent OnDataChanged { get; set; }` | [TsgcChartNotifyEvent](../types/TsgcChartNotifyEvent.md) | |
| `TsgcChartBinanceTradeEvent OnTrade { get; set; }` | [TsgcChartBinanceTradeEvent](../types/TsgcChartBinanceTradeEvent.md) | Public. With `Stream = cbsTrade`, fires for every trade of **Symbol** while the source is active, before the trade is appended or aggregated: aTime is the trade time (UTC), aPrice the price and aQty the quantity (0 when the message has no `q`). |
| `TsgcChartSeries Series { get; set; }` | [TsgcChartSeries](../types/TsgcChartSeries.md) | |
| `TsgcChartBinanceStream Stream { get; set; }` | [TsgcChartBinanceStream](../types/TsgcChartBinanceStream.md) | `cbsKLine`, `cbsTicker` or `cbsTrade`. |
| `string Symbol { get; set; }` | `string` | The Binance symbol to chart, for example `BTCUSDT`. |
| `int Throttle { get; set; }` | `int` | |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `void BeginUpdate()` | `void` | |
| `void Clear()` | `void` | |
| `void Dispose()` | `void` | |
| `void EndUpdate()` | `void` | |
| `bool ProcessMessage(string aText)` | `bool` | Charts one Binance message as if it came from **API.Client**. False when it is not a message of **Stream**/**Symbol**/**Interval**, or nothing was charted. |
| `int Subscribe()` | `int` | Subscribes to **Stream** for **Symbol** (and **Interval** for klines). Returns the id the API returns. |
| `int Unsubscribe()` | `int` | Unsubscribes from the same stream. Returns the id the API returns. |

