# TsgcChartDataSource_SSE

unit: sgcChartsWS_DataSource_SSE

Add `sgcChartsWS_DataSource_SSE` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcChartsWS_DataSource_SSE

Chart data source fed by an sgcWebSockets HTTP client's Server-Sent Events stream. The component descends from TsgcChartDataSource and inherits **Buffer**, **OHLCBuffer**, **Mapping**, **Throttle** and the before-append and data-changed events. See Bridge Overview for how the handler chaining works.

Each SSE event's data is read as JSON through **Mapping**. An event split across more than one stream chunk is buffered internally until it is complete.

### Example: Charting an SSE feed

```pascal
var
  vBuffer: TsgcChartBuffer;
  vSource: TsgcChartDataSource_SSE;
  vClient: TsgcHTTP1Client;
begin
  vBuffer := TsgcChartBuffer.Create(4096, cbmOverwrite);
  try
    vClient := TsgcHTTP1Client.Create(nil);
    try
      vSource := TsgcChartDataSource_SSE.Create(nil);
      try
        vSource.Buffer := vBuffer;
        vSource.Client := vClient;
        vSource.Mapping.XPath := 'ts';
        vSource.Mapping.TimeFormat := ctfUnixSeconds;
        vSource.Mapping.YPath := 'value';

        vClient.GetSSE('https://example.com/stream');
      finally
        vSource.Free;
      end;
    finally
      vClient.Free;
    end;
  finally
    vBuffer.Free;
  end;
end;
```

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `Active: Boolean` | `Boolean` | `__property bool Active;` | Installs or removes the hook on **Client**. |
| `Client: TsgcHTTP1Client` | `TsgcHTTP1Client` | `__property TsgcHTTP1Client * Client;` | The HTTP client whose `OnSSEMessage` is hooked. |
| `Buffer: TsgcChartBuffer` | [TsgcChartBuffer](../types/TsgcChartBuffer.md) | `__property TsgcChartBuffer * Buffer;` |  |
| `OHLCBuffer: TsgcChartOHLCBuffer` | [TsgcChartOHLCBuffer](../types/TsgcChartOHLCBuffer.md) | `__property TsgcChartOHLCBuffer * OHLCBuffer;` |  |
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
function ProcessChunk(const aText: string): Integer;
procedure ResetStream;
procedure BeginUpdate;
procedure EndUpdate;
procedure Clear;
```

C++Builder

```cpp
int __fastcall ProcessChunk(const UnicodeString aText);
void __fastcall ResetStream();
void __fastcall BeginUpdate();
void __fastcall EndUpdate();
void __fastcall Clear();
```

| Methods | Description |
| --- | --- |
| `ProcessChunk` | Charts the complete events of one stream chunk, as if it came from **Client**. An incomplete event waits for the next chunk. Returns the number of events whose data was valid JSON. |
| `ResetStream` | Drops a buffered incomplete event. |

## Method details

### ProcessChunk

Charts the complete events of one stream chunk, as if it came from **Client**. An incomplete event waits for the next chunk. Returns the number of events whose data was valid JSON.

```pascal
function ProcessChunk(const aText: string): Integer;
```

```cpp
int __fastcall ProcessChunk(const UnicodeString aText);
```

**Returns:** Integer

### ResetStream

Drops a buffered incomplete event.

```pascal
procedure ResetStream;
```

```cpp
void __fastcall ResetStream();
```

