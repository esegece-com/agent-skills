# TsgcChartDataSource_Table

unit: sgcCharts_DataSource_Table

Add `sgcCharts_DataSource_Table` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `Table: TComponent` | `TComponent` | `__property TComponent * Table;` |
| `XColumn: string` | `string` | `__property UnicodeString XColumn;` |
| `YColumn: string` | `string` | `__property UnicodeString YColumn;` |
| `LabelColumn: string` | `string` | `__property UnicodeString LabelColumn;` |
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
procedure SetTable(const aTable: IsgcUITable);
function GetTable: IsgcUITable;
procedure LoadFromTable;
procedure Refresh;
procedure BeginUpdate;
procedure EndUpdate;
procedure Clear;
```

C++Builder

```cpp
void __fastcall SetTable(const _di_IsgcUITable aTable);
_di_IsgcUITable __fastcall GetTable();
void __fastcall LoadFromTable();
void __fastcall Refresh();
void __fastcall BeginUpdate();
void __fastcall EndUpdate();
void __fastcall Clear();
```

