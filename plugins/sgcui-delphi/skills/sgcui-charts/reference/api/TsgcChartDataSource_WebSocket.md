# TsgcChartDataSource_WebSocket

unit: sgcChartsWS_DataSource_WebSocket

Add `sgcChartsWS_DataSource_WebSocket` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcChartsWS_DataSource_WebSocket

Chart data source fed by an sgcWebSockets WebSocket client. The component descends from TsgcChartDataSource and inherits **Buffer**, **OHLCBuffer**, **Mapping**, **Throttle** and the before-append and data-changed events. See Bridge Overview for how the handler chaining works.

Every text message the client receives is treated as JSON and read through **Mapping**. **MessageFilter** is an optional path that must exist in the message for it to be charted; leave it empty to chart every message.

### Example: Charting a JSON feed over WebSocket

```pascal
var
  vBuffer: TsgcChartBuffer;
  vSource: TsgcChartDataSource_WebSocket;
  vClient: TsgcWebSocketClient;
begin
  vBuffer := TsgcChartBuffer.Create(4096, cbmOverwrite);
  try
    vClient := TsgcWebSocketClient.Create(nil);
    try
      vClient.URL := 'wss://example.com/feed';

      vSource := TsgcChartDataSource_WebSocket.Create(nil);
      try
        vSource.Buffer := vBuffer;
        vSource.Client := vClient;
        vSource.Mapping.XPath := 'ts';
        vSource.Mapping.TimeFormat := ctfUnixMilliseconds;
        vSource.Mapping.YPath := 'price';

        vClient.Active := True;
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
| `Client: TsgcWebSocketClient` | `TsgcWebSocketClient` | `__property TsgcWebSocketClient * Client;` | The WebSocket client whose `OnMessage` is hooked. |
| `MessageFilter: string` | `string` | `__property UnicodeString MessageFilter;` | A path that must exist in the message for it to be charted. Empty charts every message. |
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
function ProcessMessage(const aText: string): Boolean;
procedure BeginUpdate;
procedure EndUpdate;
procedure Clear;
```

C++Builder

```cpp
bool __fastcall ProcessMessage(const UnicodeString aText);
void __fastcall BeginUpdate();
void __fastcall EndUpdate();
void __fastcall Clear();
```

| Methods | Description |
| --- | --- |
| `ProcessMessage` | Charts one message as if it came from **Client**. False when the message is not valid JSON or **MessageFilter** does not exist in it. |

## Method details

### ProcessMessage

Charts one message as if it came from **Client**. False when the message is not valid JSON or **MessageFilter** does not exist in it.

```pascal
function ProcessMessage(const aText: string): Boolean;
```

```cpp
bool __fastcall ProcessMessage(const UnicodeString aText);
```

**Returns:** Boolean

