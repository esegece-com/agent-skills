# TsgcChartDataSource_CSV

unit: sgcCharts_DataSource_CSV

Add `sgcCharts_DataSource_CSV` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `Delimiter: Char` | `Char` | `__property wchar_t Delimiter;` |
| `HasHeader: Boolean` | `Boolean` | `__property bool HasHeader;` |
| `DecimalSeparator: Char` | `Char` | `__property wchar_t DecimalSeparator;` |
| `Buffer: TsgcChartBuffer` | [TsgcChartBuffer](../types/TsgcChartBuffer.md) | `__property TsgcChartBuffer * Buffer;` |
| `OHLCBuffer: TsgcChartOHLCBuffer` | [TsgcChartOHLCBuffer](../types/TsgcChartOHLCBuffer.md) | `__property TsgcChartOHLCBuffer * OHLCBuffer;` |
| `Active: Boolean` | `Boolean` | `__property bool Active;` |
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
procedure LoadFromString(const aText: string);
procedure LoadFromStream(aStream: TStream);
procedure LoadFromFile(const aFileName: string);
procedure BeginUpdate;
procedure EndUpdate;
procedure Clear;
```

C++Builder

```cpp
void __fastcall LoadFromString(const UnicodeString aText);
void __fastcall LoadFromStream(TStream * aStream);
void __fastcall LoadFromFile(const UnicodeString aFileName);
void __fastcall BeginUpdate();
void __fastcall EndUpdate();
void __fastcall Clear();
```

