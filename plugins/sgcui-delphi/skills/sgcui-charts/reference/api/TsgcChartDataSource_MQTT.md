# TsgcChartDataSource_MQTT

unit: sgcChartsWS_DataSource_MQTT

Add `sgcChartsWS_DataSource_MQTT` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcChartsWS_DataSource_MQTT

Chart data source fed by an sgcWebSockets MQTT client. The component descends from TsgcChartDataSource and inherits **Buffer**, **OHLCBuffer**, **Mapping**, **Throttle** and the before-append and data-changed events. See Bridge Overview for how the handler chaining works.

**TopicFilter** selects the publishes that are charted, with the MQTT wildcards `+` (one level) and `#` (this and every lower level); an empty **TopicFilter** charts every publish.

**PayloadFormat** `cpfJSON` reads the payload through **Mapping** (a JSON object or an array of records); `cpfNumber` parses the payload as a number (Y, with `.` as decimal separator whatever the locale) and uses `Now` as X.

### Example: Charting sensor readings from MQTT

The **Client** property takes the `TsgcWSPClient_MQTT` protocol component, which is itself attached to the transport client (a `TsgcWebSocketClient` here) through its own **Client** property, the same way any sgcWebSockets MQTT client is wired.

```pascal
var
  vBuffer: TsgcChartBuffer;
  vSource: TsgcChartDataSource_MQTT;
  vWSClient: TsgcWebSocketClient;
  vMQTT: TsgcWSPClient_MQTT;
begin
  vBuffer := TsgcChartBuffer.Create(4096, cbmOverwrite);
  try
    vWSClient := TsgcWebSocketClient.Create(nil);
    try
      vMQTT := TsgcWSPClient_MQTT.Create(nil);
      try
        vMQTT.Client := vWSClient;
        vWSClient.Host := 'broker.example.com';
        vWSClient.Port := 15675;

        vSource := TsgcChartDataSource_MQTT.Create(nil);
        try
          vSource.Buffer := vBuffer;
          vSource.Client := vMQTT;
          vSource.TopicFilter := 'sensors/+/temperature';
          vSource.PayloadFormat := cpfJSON;
          vSource.Mapping.XPath := 'ts';
          vSource.Mapping.TimeFormat := ctfUnixSeconds;
          vSource.Mapping.YPath := 'value';

          vWSClient.Active := True;
          vMQTT.Subscribe('sensors/+/temperature');
        finally
          vSource.Free;
        end;
      finally
        vMQTT.Free;
      end;
    finally
      vWSClient.Free;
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
| `Client: TsgcWSPClient_MQTT` | `TsgcWSPClient_MQTT` | `__property TsgcWSPClient_MQTT * Client;` | The MQTT client whose `OnMQTTPublish` is hooked. |
| `PayloadFormat: TsgcChartMQTTPayloadFormat` | [TsgcChartMQTTPayloadFormat](../types/TsgcChartMQTTPayloadFormat.md) | `__property TsgcChartMQTTPayloadFormat PayloadFormat;` | `cpfJSON` or `cpfNumber`. See above. |
| `TopicFilter: string` | `string` | `__property UnicodeString TopicFilter;` | MQTT topic filter (`+`, `#`). Empty charts every publish. |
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

| Methods | Description |
| --- | --- |
| `ProcessPublish` | Charts one publish as if it came from **Client**. False when the topic does not match **TopicFilter** or the payload cannot be read. |

## Method details

### ProcessPublish

Charts one publish as if it came from **Client**. False when the topic does not match **TopicFilter** or the payload cannot be read.

```pascal
function ProcessPublish(const aTopic, aText: string): Boolean;
```

```cpp
bool __fastcall ProcessPublish(const UnicodeString aTopic, const UnicodeString aText);
```

**Returns:** Boolean

