# TsgcDashboardSource_MQTT

namespace: esegece.sgcDashboard
assembly: esegece.sgcDashboard.sgcWebSockets
host: none (model, shared by every host)
delphi: TsgcDashboardSource_MQTT (unit sgcDashboardWS_Source_MQTT)

Add `using esegece.sgcDashboard;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcDashboardWS_Source_MQTT

**TsgcDashboardSource_MQTT** feeds a KPI card from the publishes of a TsgcWSPClient_MQTT. While the source is Active and Client is assigned, at run time only, the source installs its own OnMQTTPublish handler on the client and keeps the handler that was there before: every publish is first read into the card and then passed to that previous handler, so the application handler still fires. Setting Active to False, clearing Client or destroying the source restores the previous handler, unless the application replaced it in the meantime. An application that assigns Client.OnMQTTPublish after the source is attached must assign it before setting Client, or toggle Active, to keep both.

**Topic** selects the publishes that are read, with the MQTT wildcards + (one level) and # (this and every lower level). An empty Topic reads every publish. The source does not subscribe, the application subscribes through the MQTT client. A plain number payload is read with an empty ValuePath. The bridge is not part of the Community edition. It needs the sgcDashboardWS packages and sgcWebSockets.

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `bool Active { get; set; }` | `bool` | When False the source ignores every message and restores the previous handler of the client. Default True. |
| `object Card { get; set; }` | `object` | The KPI card to feed: a TsgcVCLKPICard or a TsgcFMXKPICard, any component that implements IsgcDashboardKPIHost. Other components are rejected. |
| `TsgcWSProtocol_MQTT_Client Client { get; set; }` | `TsgcWSProtocol_MQTT_Client` | The MQTT client whose publishes are read. |
| `TsgcDashboardSourceValueEvent OnValue { get; set; }` | [TsgcDashboardSourceValueEvent](../types/TsgcDashboardSourceValueEvent.md) | procedure(Sender: TObject; aValue: Double). A value was read and the card was updated. Main thread on Delphi 2010 and later. |
| `string TitlePath { get; set; }` | `string` | When set, copies that JSON value into the Title of the card. |
| `string Topic { get; set; }` | `string` | MQTT topic filter of the publishes to read. Empty reads every publish. |
| `string TrendValuePath { get; set; }` | `string` | When set, copies that JSON value into the TrendValue of the card. |
| `string ValueFormat { get; set; }` | `string` | Format string for the Value text of the card, passed to Format with the number. Default '%.2f'. The output uses the decimal separator of the application locale. |
| `string ValuePath { get; set; }` | `string` | JSON path of the number in every message, for example 'price' or 'data.items[0].value'. A number or a numeric string is accepted, with '.' as the decimal separator whatever the locale. Empty reads the whole message as the number. |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `void Dispose()` | `void` | |
| `bool ProcessPublish(string aTopic, string aText)` | `bool` | Reads one publish as if it came from Client. False when the topic does not match Topic or the payload cannot be read. |

