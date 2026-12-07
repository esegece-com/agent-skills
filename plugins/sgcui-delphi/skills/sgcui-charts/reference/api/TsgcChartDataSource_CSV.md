# TsgcChartDataSource_CSV

unit: sgcCharts_DataSource_CSV

Add `sgcCharts_DataSource_CSV` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcCharts_DataSource_CSV

Loads chart data from CSV text (RFC 4180). The component descends from TsgcChartDataSource and inherits **Buffer**, **OHLCBuffer**, **Mapping**, **Active**, **Throttle** and the before-append and data-changed events.

Fields are separated by **Delimiter**; a field may be quoted with `"`, and a quoted field may hold the delimiter, line breaks and doubled quotes. Lines end with CRLF, LF or CR; empty lines are skipped. When **HasHeader** is True the first record names the columns.

**Mapping** paths select the columns: a header name (case-insensitive) or a 0-based column index. Numbers use **DecimalSeparator** (`.` by default) whatever the locale. A row whose mapped values are missing or not numeric is skipped. The loads append to the buffers (call **Clear** first to replace the data) and send one notification at the end.

### Example: Loading points from a CSV file

```pascal
var
  vBuffer: TsgcChartBuffer;
  vSource: TsgcChartDataSource_CSV;
begin
  vBuffer := TsgcChartBuffer.Create(8192, cbmOverwrite);
  try
    vSource := TsgcChartDataSource_CSV.Create(nil);
    try
      vSource.Buffer := vBuffer;
      vSource.HasHeader := True;
      vSource.Mapping.XPath := 'time';
      vSource.Mapping.YPath := 'value';
      vSource.LoadFromFile('sensor.csv');
    finally
      vSource.Free;
    end;
  finally
    vBuffer.Free;
  end;
end;
```

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `Delimiter: Char` | `Char` | `__property wchar_t Delimiter;` | Field separator. |
| `HasHeader: Boolean` | `Boolean` | `__property bool HasHeader;` | When True, the first record names the columns and Mapping paths can use those names instead of a column index. |
| `DecimalSeparator: Char` | `Char` | `__property wchar_t DecimalSeparator;` | Decimal separator used to parse numeric fields, whatever the locale. |
| `Buffer: TsgcChartBuffer` | [TsgcChartBuffer](../types/TsgcChartBuffer.md) | `__property TsgcChartBuffer * Buffer;` |  |
| `OHLCBuffer: TsgcChartOHLCBuffer` | [TsgcChartOHLCBuffer](../types/TsgcChartOHLCBuffer.md) | `__property TsgcChartOHLCBuffer * OHLCBuffer;` |  |
| `Active: Boolean` | `Boolean` | `__property bool Active;` |  |
| `Mapping: TsgcChartDataMapping` | [TsgcChartDataMapping](../types/TsgcChartDataMapping.md) | `__property TsgcChartDataMapping * Mapping;` |  |
| `Throttle: Integer` | `Integer` | `__property int Throttle;` |  |
| `Series: TsgcChartSeries` | [TsgcChartSeries](../types/TsgcChartSeries.md) | `__property TsgcChartSeries * Series;` |  |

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

| Methods | Description |
| --- | --- |
| `LoadFromString` | Loads from a CSV string. |
| `LoadFromStream` | Loads from a stream of UTF-8 text; a BOM is optional. |
| `LoadFromFile` | Loads from a UTF-8 file; a BOM is optional. |

## Method details

### LoadFromString

Loads from a CSV string.

```pascal
procedure LoadFromString(const aText: string);
```

```cpp
void __fastcall LoadFromString(const UnicodeString aText);
```

### LoadFromStream

Loads from a stream of UTF-8 text; a BOM is optional.

```pascal
procedure LoadFromStream(aStream: TStream);
```

```cpp
void __fastcall LoadFromStream(TStream * aStream);
```

### LoadFromFile

Loads from a UTF-8 file; a BOM is optional.

```pascal
procedure LoadFromFile(const aFileName: string);
```

```cpp
void __fastcall LoadFromFile(const UnicodeString aFileName);
```

