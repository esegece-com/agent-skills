# TsgcChartDataSource_Manual

unit: sgcCharts_DataSource

Add `sgcCharts_DataSource` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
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
function AppendValue(const aX, aY: Double): Boolean;
function AppendOHLC(const aX, aOpen, aHigh, aLow, aClose: Double; const aVolume: Double = 0): Boolean;
function AppendJSON(const aJSON: string): Boolean;
function AppendCategory(const aText: string; aValue: Double): Boolean;
function AppendLine(aKey: Double; const aValues: array of Double): Boolean;
procedure BeginUpdate;
procedure EndUpdate;
procedure Clear;
```

C++Builder

```cpp
bool __fastcall AppendValue(const double aX, const double aY);
bool __fastcall AppendOHLC(const double aX, const double aOpen, const double aHigh, const double aLow, const double aClose, const double aVolume = 0);
bool __fastcall AppendJSON(const UnicodeString aJSON);
bool __fastcall AppendCategory(const UnicodeString aText, double aValue);
bool __fastcall AppendLine(double aKey, const double *aValues, const NativeInt aValues_High);
void __fastcall BeginUpdate();
void __fastcall EndUpdate();
void __fastcall Clear();
```

