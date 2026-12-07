# TsgcChartDataSource_JSON

unit: sgcCharts_DataSource_JSON

Add `sgcCharts_DataSource_JSON` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcCharts_DataSource_JSON

Loads chart data from a JSON document. The component descends from TsgcChartDataSource and inherits **Buffer**, **OHLCBuffer**, **Mapping**, **Active**, **Throttle** and the before-append and data-changed events.

**ArrayPath** selects the records; an empty **ArrayPath** is the document root. An array of objects or arrays gives one record per element, an object gives one record. Each record is then read through **Mapping**, exactly as described on TsgcChartDataSource. The loads append to the buffers, so call **Clear** first to replace the data instead of adding to it, and they send one notification at the end. Malformed JSON or a missing **ArrayPath** raise `EsgcChartJSONError`.

### Example: Loading candles from a JSON array

```pascal
var
  vOHLC: TsgcChartOHLCBuffer;
  vSource: TsgcChartDataSource_JSON;
const
  CS_JSON = '[{"t":1700000000,"o":100,"h":105,"l":99,"c":103,"v":10}]';
begin
  vOHLC := TsgcChartOHLCBuffer.Create(4096, cbmOverwrite);
  try
    vSource := TsgcChartDataSource_JSON.Create(nil);
    try
      vSource.OHLCBuffer := vOHLC;
      vSource.Mapping.XPath := 't';
      vSource.Mapping.TimeFormat := ctfUnixSeconds;
      vSource.Mapping.OpenPath := 'o';
      vSource.Mapping.HighPath := 'h';
      vSource.Mapping.LowPath := 'l';
      vSource.Mapping.ClosePath := 'c';
      vSource.Mapping.VolumePath := 'v';
      vSource.LoadFromString(CS_JSON);
    finally
      vSource.Free;
    end;
  finally
    vOHLC.Free;
  end;
end;
```

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `ArrayPath: string` | `string` | `__property UnicodeString ArrayPath;` | Path to the array (or object) of records inside the document. Empty means the document root. |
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
procedure LoadFromString(const aJSON: string);
procedure LoadFromStream(aStream: TStream);
procedure LoadFromFile(const aFileName: string);
procedure BeginUpdate;
procedure EndUpdate;
procedure Clear;
```

C++Builder

```cpp
void __fastcall LoadFromString(const UnicodeString aJSON);
void __fastcall LoadFromStream(TStream * aStream);
void __fastcall LoadFromFile(const UnicodeString aFileName);
void __fastcall BeginUpdate();
void __fastcall EndUpdate();
void __fastcall Clear();
```

| Methods | Description |
| --- | --- |
| `LoadFromString` | Loads from a JSON string. |
| `LoadFromStream` | Loads from a stream of UTF-8 text; a BOM is optional. |
| `LoadFromFile` | Loads from a UTF-8 file; a BOM is optional. |

## Method details

### LoadFromString

Loads from a JSON string.

```pascal
procedure LoadFromString(const aJSON: string);
```

```cpp
void __fastcall LoadFromString(const UnicodeString aJSON);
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

