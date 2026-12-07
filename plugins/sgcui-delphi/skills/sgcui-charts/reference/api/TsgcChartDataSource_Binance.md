# TsgcChartDataSource_Binance

unit: sgcChartsWS_DataSource_Binance

Add `sgcChartsWS_DataSource_Binance` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcChartsWS_DataSource_Binance

Chart data source fed by the sgcWebSockets Binance API client. The component descends from TsgcChartDataSource and inherits **Buffer**, **OHLCBuffer**, **Throttle** and the before-append and data-changed events (it does not use the inherited **Mapping**, since Binance message shapes are fixed per stream). See Bridge Overview for how the handler chaining works.

**Stream** selects what is charted: `cbsKLine` charts candles (into **OHLCBuffer**) built from kline/candlestick events for **Symbol** and **Interval**; `cbsTicker` and `cbsTrade` chart a value (into **Buffer**) from the matching ticker or trade stream for **Symbol**. **ClosedOnly**, when `cbsKLine` is used, charts only klines whose candle has closed rather than every in-progress update.

With `cbsTrade`, **OnTrade** reports every trade of **Symbol** with its time, price and quantity (the `q` field) before it is charted. In the financial edition, assign a TsgcChartAggregator to **Aggregator** to build candles from the trades: each trade then goes to `Aggregator.AddTrade(time, price, quantity)` instead of **Buffer**, so the candles of the aggregator's series carry the traded volume, the trades themselves are not plotted as a line and `OnBeforeAppend` does not fire for them. With **Aggregator** nil the trades are charted into **Buffer** as before.

### Example: Charting live Binance klines

```pascal
var
  vOHLC: TsgcChartOHLCBuffer;
  vSource: TsgcChartDataSource_Binance;
  vAPI: TsgcWSAPI_Binance;
begin
  vOHLC := TsgcChartOHLCBuffer.Create(2048, cbmOverwrite);
  try
    vAPI := TsgcWSAPI_Binance.Create(nil);
    try
      vSource := TsgcChartDataSource_Binance.Create(nil);
      try
        vSource.OHLCBuffer := vOHLC;
        vSource.API := vAPI;
        vSource.Stream := cbsKLine;
        vSource.Symbol := 'BTCUSDT';
        vSource.Interval := bci1m;
        vSource.ClosedOnly := False;

        vSource.Subscribe;
      finally
        vSource.Free;
      end;
    finally
      vAPI.Free;
    end;
  finally
    vOHLC.Free;
  end;
end;
```

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `Active: Boolean` | `Boolean` | `__property bool Active;` | Installs or removes the hook on **API**'s client. |
| `Aggregator: TsgcChartAggregator` | [TsgcChartAggregator](../types/TsgcChartAggregator.md) | `__property TsgcChartAggregator * Aggregator;` | Financial edition. With `Stream = cbsTrade`, every trade is passed to `Aggregator.AddTrade` with its time, price and quantity instead of being appended to **Buffer**. Cleared when the aggregator is freed. |
| `API: TsgcWSAPI_Binance` | `TsgcWSAPI_Binance` | `__property TsgcWSAPI_Binance * API;` | The Binance API component whose client messages are hooked. |
| `ClosedOnly: Boolean` | `Boolean` | `__property bool ClosedOnly;` | With `Stream = cbsKLine`, charts only closed candles. |
| `Interval: TsgcWSBinanceChartIntervals` | `TsgcWSBinanceChartIntervals` | `__property TsgcWSBinanceChartIntervals * Interval;` | Kline interval, used when `Stream = cbsKLine`. |
| `Stream: TsgcChartBinanceStream` | [TsgcChartBinanceStream](../types/TsgcChartBinanceStream.md) | `__property TsgcChartBinanceStream Stream;` | `cbsKLine`, `cbsTicker` or `cbsTrade`. |
| `Symbol: string` | `string` | `__property UnicodeString Symbol;` | The Binance symbol to chart, for example `BTCUSDT`. |
| `Buffer: TsgcChartBuffer` | [TsgcChartBuffer](../types/TsgcChartBuffer.md) | `__property TsgcChartBuffer * Buffer;` |  |
| `OHLCBuffer: TsgcChartOHLCBuffer` | [TsgcChartOHLCBuffer](../types/TsgcChartOHLCBuffer.md) | `__property TsgcChartOHLCBuffer * OHLCBuffer;` |  |
| `Mapping: TsgcChartDataMapping` | [TsgcChartDataMapping](../types/TsgcChartDataMapping.md) | `__property TsgcChartDataMapping * Mapping;` |  |
| `Throttle: Integer` | `Integer` | `__property int Throttle;` |  |
| `Series: TsgcChartSeries` | [TsgcChartSeries](../types/TsgcChartSeries.md) | `__property TsgcChartSeries * Series;` |  |

## Events

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `OnTrade: TsgcChartBinanceTradeEvent` | [TsgcChartBinanceTradeEvent](../types/TsgcChartBinanceTradeEvent.md) | `__property TsgcChartBinanceTradeEvent OnTrade;` | Public. With `Stream = cbsTrade`, fires for every trade of **Symbol** while the source is active, before the trade is appended or aggregated: aTime is the trade time (UTC), aPrice the price and aQty the quantity (0 when the message has no `q`). |
| `OnBeforeAppend: TsgcChartBeforeAppendEvent` | [TsgcChartBeforeAppendEvent](../types/TsgcChartBeforeAppendEvent.md) | `__property TsgcChartBeforeAppendEvent OnBeforeAppend;` |  |
| `OnBeforeAppendOHLC: TsgcChartBeforeAppendOHLCEvent` | [TsgcChartBeforeAppendOHLCEvent](../types/TsgcChartBeforeAppendOHLCEvent.md) | `__property TsgcChartBeforeAppendOHLCEvent OnBeforeAppendOHLC;` |  |
| `OnDataChanged: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnDataChanged;` |  |

## Methods

Delphi

```pascal
function Subscribe: Integer;
function Unsubscribe: Integer;
function ProcessMessage(const aText: string): Boolean;
procedure BeginUpdate;
procedure EndUpdate;
procedure Clear;
```

C++Builder

```cpp
int __fastcall Subscribe();
int __fastcall Unsubscribe();
bool __fastcall ProcessMessage(const UnicodeString aText);
void __fastcall BeginUpdate();
void __fastcall EndUpdate();
void __fastcall Clear();
```

| Methods | Description |
| --- | --- |
| `Subscribe` | Subscribes to **Stream** for **Symbol** (and **Interval** for klines). Returns the id the API returns. |
| `Unsubscribe` | Unsubscribes from the same stream. Returns the id the API returns. |
| `ProcessMessage` | Charts one Binance message as if it came from **API.Client**. False when it is not a message of **Stream**/**Symbol**/**Interval**, or nothing was charted. |

## Method details

### Subscribe

Subscribes to **Stream** for **Symbol** (and **Interval** for klines). Returns the id the API returns.

```pascal
function Subscribe: Integer;
```

```cpp
int __fastcall Subscribe();
```

**Returns:** Integer

### Unsubscribe

Unsubscribes from the same stream. Returns the id the API returns.

```pascal
function Unsubscribe: Integer;
```

```cpp
int __fastcall Unsubscribe();
```

**Returns:** Integer

### ProcessMessage

Charts one Binance message as if it came from **API.Client**. False when it is not a message of **Stream**/**Symbol**/**Interval**, or nothing was charted.

```pascal
function ProcessMessage(const aText: string): Boolean;
```

```cpp
bool __fastcall ProcessMessage(const UnicodeString aText);
```

**Returns:** Boolean

