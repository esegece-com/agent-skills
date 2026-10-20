# TsgcChartDataSource_DataSet

unit: sgcCharts_DataSource_DataSet

Add `sgcCharts_DataSource_DataSet` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `DataSet: TDataSet` | `TDataSet` | `__property TDataSet * DataSet;` |
| `XField: string` | `string` | `__property UnicodeString XField;` |
| `YField: string` | `string` | `__property UnicodeString YField;` |
| `OpenField: string` | `string` | `__property UnicodeString OpenField;` |
| `HighField: string` | `string` | `__property UnicodeString HighField;` |
| `LowField: string` | `string` | `__property UnicodeString LowField;` |
| `CloseField: string` | `string` | `__property UnicodeString CloseField;` |
| `VolumeField: string` | `string` | `__property UnicodeString VolumeField;` |
| `LabelField: string` | `string` | `__property UnicodeString LabelField;` |
| `ExtraFields: string` | `string` | `__property UnicodeString ExtraFields;` |
| `Live: Boolean` | `Boolean` | `__property bool Live;` |
| `FollowCursor: Boolean` | `Boolean` | `__property bool FollowCursor;` |
| `Buffer: TsgcChartBuffer` | [TsgcChartBuffer](../types/TsgcChartBuffer.md) | `__property TsgcChartBuffer * Buffer;` |
| `OHLCBuffer: TsgcChartOHLCBuffer` | [TsgcChartOHLCBuffer](../types/TsgcChartOHLCBuffer.md) | `__property TsgcChartOHLCBuffer * OHLCBuffer;` |
| `Active: Boolean` | `Boolean` | `__property bool Active;` |
| `Mapping: TsgcChartDataMapping` | [TsgcChartDataMapping](../types/TsgcChartDataMapping.md) | `__property TsgcChartDataMapping * Mapping;` |
| `Throttle: Integer` | `Integer` | `__property int Throttle;` |
| `Series: TsgcChartSeries` | [TsgcChartSeries](../types/TsgcChartSeries.md) | `__property TsgcChartSeries * Series;` |

## Events

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `OnRecordScroll: TsgcChartRecordScrollEvent` | [TsgcChartRecordScrollEvent](../types/TsgcChartRecordScrollEvent.md) | `__property TsgcChartRecordScrollEvent OnRecordScroll;` |
| `OnBeforeAppend: TsgcChartBeforeAppendEvent` | [TsgcChartBeforeAppendEvent](../types/TsgcChartBeforeAppendEvent.md) | `__property TsgcChartBeforeAppendEvent OnBeforeAppend;` |
| `OnBeforeAppendOHLC: TsgcChartBeforeAppendOHLCEvent` | [TsgcChartBeforeAppendOHLCEvent](../types/TsgcChartBeforeAppendOHLCEvent.md) | `__property TsgcChartBeforeAppendOHLCEvent OnBeforeAppendOHLC;` |
| `OnDataChanged: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnDataChanged;` |

## Methods

Delphi

```pascal
procedure LoadFromDataSet;
procedure Refresh;
procedure BeginUpdate;
procedure EndUpdate;
procedure Clear;
```

C++Builder

```cpp
void __fastcall LoadFromDataSet();
void __fastcall Refresh();
void __fastcall BeginUpdate();
void __fastcall EndUpdate();
void __fastcall Clear();
```

