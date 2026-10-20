# TsgcChartDataSource_Binance

unit: sgcChartsWS_DataSource_Binance

Add `sgcChartsWS_DataSource_Binance` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `Active: Boolean` | `Boolean` | `__property bool Active;` |
| `Aggregator: TsgcChartAggregator` | [TsgcChartAggregator](../types/TsgcChartAggregator.md) | `__property TsgcChartAggregator * Aggregator;` |
| `API: TsgcWSAPI_Binance` | `TsgcWSAPI_Binance` | `__property TsgcWSAPI_Binance * API;` |
| `ClosedOnly: Boolean` | `Boolean` | `__property bool ClosedOnly;` |
| `Interval: TsgcWSBinanceChartIntervals` | `TsgcWSBinanceChartIntervals` | `__property TsgcWSBinanceChartIntervals * Interval;` |
| `Stream: TsgcChartBinanceStream` | [TsgcChartBinanceStream](../types/TsgcChartBinanceStream.md) | `__property TsgcChartBinanceStream Stream;` |
| `Symbol: string` | `string` | `__property UnicodeString Symbol;` |
| `Buffer: TsgcChartBuffer` | [TsgcChartBuffer](../types/TsgcChartBuffer.md) | `__property TsgcChartBuffer * Buffer;` |
| `OHLCBuffer: TsgcChartOHLCBuffer` | [TsgcChartOHLCBuffer](../types/TsgcChartOHLCBuffer.md) | `__property TsgcChartOHLCBuffer * OHLCBuffer;` |
| `Mapping: TsgcChartDataMapping` | [TsgcChartDataMapping](../types/TsgcChartDataMapping.md) | `__property TsgcChartDataMapping * Mapping;` |
| `Throttle: Integer` | `Integer` | `__property int Throttle;` |
| `Series: TsgcChartSeries` | [TsgcChartSeries](../types/TsgcChartSeries.md) | `__property TsgcChartSeries * Series;` |

## Events

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `OnTrade: TsgcChartBinanceTradeEvent` | [TsgcChartBinanceTradeEvent](../types/TsgcChartBinanceTradeEvent.md) | `__property TsgcChartBinanceTradeEvent OnTrade;` |
| `OnBeforeAppend: TsgcChartBeforeAppendEvent` | [TsgcChartBeforeAppendEvent](../types/TsgcChartBeforeAppendEvent.md) | `__property TsgcChartBeforeAppendEvent OnBeforeAppend;` |
| `OnBeforeAppendOHLC: TsgcChartBeforeAppendOHLCEvent` | [TsgcChartBeforeAppendOHLCEvent](../types/TsgcChartBeforeAppendOHLCEvent.md) | `__property TsgcChartBeforeAppendOHLCEvent OnBeforeAppendOHLC;` |
| `OnDataChanged: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnDataChanged;` |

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

