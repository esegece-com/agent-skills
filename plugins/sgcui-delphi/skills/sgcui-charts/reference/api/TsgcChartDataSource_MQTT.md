# TsgcChartDataSource_MQTT

unit: sgcChartsWS_DataSource_MQTT

Add `sgcChartsWS_DataSource_MQTT` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `Active: Boolean` | `Boolean` | `__property bool Active;` |
| `Client: TsgcWSPClient_MQTT` | `TsgcWSPClient_MQTT` | `__property TsgcWSPClient_MQTT * Client;` |
| `PayloadFormat: TsgcChartMQTTPayloadFormat` | [TsgcChartMQTTPayloadFormat](../types/TsgcChartMQTTPayloadFormat.md) | `__property TsgcChartMQTTPayloadFormat PayloadFormat;` |
| `TopicFilter: string` | `string` | `__property UnicodeString TopicFilter;` |
| `Buffer: TsgcChartBuffer` | [TsgcChartBuffer](../types/TsgcChartBuffer.md) | `__property TsgcChartBuffer * Buffer;` |
| `OHLCBuffer: TsgcChartOHLCBuffer` | [TsgcChartOHLCBuffer](../types/TsgcChartOHLCBuffer.md) | `__property TsgcChartOHLCBuffer * OHLCBuffer;` |
| `Mapping: TsgcChartDataMapping` | [TsgcChartDataMapping](../types/TsgcChartDataMapping.md) | `__property TsgcChartDataMapping * Mapping;` |
| `Throttle: Integer` | `Integer` | `__property int Throttle;` |
| `Series: TsgcChartSeries` | [TsgcChartSeries](../types/TsgcChartSeries.md) | `__property TsgcChartSeries * Series;` |

## Events

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `OnBeforeAppend: TsgcChartBeforeAppendEvent` | [TsgcChartBeforeAppendEvent](../types/TsgcChartBeforeAppendEvent.md) | `__property TsgcChartBeforeAppendEvent OnBeforeAppend;` |
| `OnBeforeAppendOHLC: TsgcChartBeforeAppendOHLCEvent` | [TsgcChartBeforeAppendOHLCEvent](../types/TsgcChartBeforeAppendOHLCEvent.md) | `__property TsgcChartBeforeAppendOHLCEvent OnBeforeAppendOHLC;` |
| `OnDataChanged: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnDataChanged;` |

## Methods

Delphi

```pascal
function ProcessPublish(const aTopic, aText: string): Boolean;
procedure BeginUpdate;
procedure EndUpdate;
procedure Clear;
```

C++Builder

```cpp
bool __fastcall ProcessPublish(const UnicodeString aTopic, const UnicodeString aText);
void __fastcall BeginUpdate();
void __fastcall EndUpdate();
void __fastcall Clear();
```

