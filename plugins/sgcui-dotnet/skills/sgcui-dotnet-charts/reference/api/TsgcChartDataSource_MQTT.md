# TsgcChartDataSource_MQTT

namespace: esegece.sgcCharts
assembly: esegece.sgcCharts.sgcWebSockets
host: none (model, shared by every host)
delphi: TsgcChartDataSource_MQTT (unit sgcChartsWS_DataSource_MQTT)

Add `using esegece.sgcCharts;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcChartsWS_DataSource_MQTT

Chart data source fed by an sgcWebSockets MQTT client. The component descends from TsgcChartDataSource and inherits **Buffer**, **OHLCBuffer**, **Mapping**, **Throttle** and the before-append and data-changed events. See Bridge Overview for how the handler chaining works.

**TopicFilter** selects the publishes that are charted, with the MQTT wildcards `+` (one level) and `#` (this and every lower level); an empty **TopicFilter** charts every publish.

**PayloadFormat** `cpfJSON` reads the payload through **Mapping** (a JSON object or an array of records); `cpfNumber` parses the payload as a number (Y, with `.` as decimal separator whatever the locale) and uses `Now` as X.

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `bool Active { get; set; }` | `bool` | Installs or removes the hook on **Client**. |
| `TsgcChartBuffer Buffer { get; set; }` | [TsgcChartBuffer](../types/TsgcChartBuffer.md) | |
| `TsgcWSProtocol_MQTT_Client Client { get; set; }` | `TsgcWSProtocol_MQTT_Client` | The MQTT client whose `OnMQTTPublish` is hooked. |
| `TsgcChartDataMapping Mapping { get; set; }` | [TsgcChartDataMapping](../types/TsgcChartDataMapping.md) | |
| `TsgcChartOHLCBuffer OHLCBuffer { get; set; }` | [TsgcChartOHLCBuffer](../types/TsgcChartOHLCBuffer.md) | |
| `TsgcChartBeforeAppendEvent OnBeforeAppend { get; set; }` | [TsgcChartBeforeAppendEvent](../types/TsgcChartBeforeAppendEvent.md) | |
| `TsgcChartBeforeAppendOHLCEvent OnBeforeAppendOHLC { get; set; }` | [TsgcChartBeforeAppendOHLCEvent](../types/TsgcChartBeforeAppendOHLCEvent.md) | |
| `TsgcChartNotifyEvent OnDataChanged { get; set; }` | [TsgcChartNotifyEvent](../types/TsgcChartNotifyEvent.md) | |
| `TsgcChartMQTTPayloadFormat PayloadFormat { get; set; }` | [TsgcChartMQTTPayloadFormat](../types/TsgcChartMQTTPayloadFormat.md) | `cpfJSON` or `cpfNumber`. See above. |
| `TsgcChartSeries Series { get; set; }` | [TsgcChartSeries](../types/TsgcChartSeries.md) | |
| `int Throttle { get; set; }` | `int` | |
| `string TopicFilter { get; set; }` | `string` | MQTT topic filter (`+`, `#`). Empty charts every publish. |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `void BeginUpdate()` | `void` | |
| `void Clear()` | `void` | |
| `void Dispose()` | `void` | |
| `void EndUpdate()` | `void` | |
| `bool ProcessPublish(string aTopic, string aText)` | `bool` | Charts one publish as if it came from **Client**. False when the topic does not match **TopicFilter** or the payload cannot be read. |

