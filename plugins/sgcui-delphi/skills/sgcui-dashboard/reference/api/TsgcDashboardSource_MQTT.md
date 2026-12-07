# TsgcDashboardSource_MQTT

unit: sgcDashboardWS_Source_MQTT

Add `sgcDashboardWS_Source_MQTT` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcDashboardWS_Source_MQTT

**TsgcDashboardSource_MQTT** feeds a KPI card from the publishes of a TsgcWSPClient_MQTT. While the source is Active and Client is assigned, at run time only, the source installs its own OnMQTTPublish handler on the client and keeps the handler that was there before: every publish is first read into the card and then passed to that previous handler, so the application handler still fires. Setting Active to False, clearing Client or destroying the source restores the previous handler, unless the application replaced it in the meantime. An application that assigns Client.OnMQTTPublish after the source is attached must assign it before setting Client, or toggle Active, to keep both.

**Topic** selects the publishes that are read, with the MQTT wildcards + (one level) and # (this and every lower level). An empty Topic reads every publish. The source does not subscribe, the application subscribes through the MQTT client. A plain number payload is read with an empty ValuePath. The bridge is not part of the Community edition. It needs the sgcDashboardWS packages and sgcWebSockets.

### Example

```pascal
procedure BindMQTT;
begin
  MQTT := TsgcWSPClient_MQTT.Create(nil);
  MQTT.Client := WSClient;

  // payloads look like {"sensor": "hall", "value": 21.5}
  SourceMQTT := TsgcDashboardSource_MQTT.Create(nil);
  SourceMQTT.Client := MQTT;
  SourceMQTT.Card := CardTemp;
  SourceMQTT.Topic := 'sensors/+/temperature';
  SourceMQTT.ValuePath := 'value';
  SourceMQTT.ValueFormat := '%.1f C';
  // the source does not subscribe: call MQTT.Subscribe in OnMQTTConnect
end;
```

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `Client: TsgcWSPClient_MQTT` | `TsgcWSPClient_MQTT` | `__property TsgcWSPClient_MQTT * Client;` | The MQTT client whose publishes are read. |
| `Topic: string` | `string` | `__property UnicodeString Topic;` | MQTT topic filter of the publishes to read. Empty reads every publish. |
| `Active: Boolean` | `Boolean` | `__property bool Active;` | When False the source ignores every message and restores the previous handler of the client. Default True. |
| `Card: TComponent` | `TComponent` | `__property TComponent * Card;` | The KPI card to feed: a TsgcVCLKPICard or a TsgcFMXKPICard, any component that implements IsgcDashboardKPIHost. Other components are rejected. |
| `TitlePath: string` | `string` | `__property UnicodeString TitlePath;` | When set, copies that JSON value into the Title of the card. |
| `TrendValuePath: string` | `string` | `__property UnicodeString TrendValuePath;` | When set, copies that JSON value into the TrendValue of the card. |
| `ValueFormat: string` | `string` | `__property UnicodeString ValueFormat;` | Format string for the Value text of the card, passed to Format with the number. Default '%.2f'. The output uses the decimal separator of the application locale. |
| `ValuePath: string` | `string` | `__property UnicodeString ValuePath;` | JSON path of the number in every message, for example 'price' or 'data.items[0].value'. A number or a numeric string is accepted, with '.' as the decimal separator whatever the locale. Empty reads the whole message as the number. |

## Events

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `OnValue: TsgcDashboardSourceValueEvent` | [TsgcDashboardSourceValueEvent](../types/TsgcDashboardSourceValueEvent.md) | `__property TsgcDashboardSourceValueEvent OnValue;` | procedure(Sender: TObject; aValue: Double). A value was read and the card was updated. Main thread on Delphi 2010 and later. |

## Methods

Delphi

```pascal
function ProcessPublish(const aTopic, aText: string): Boolean;
```

C++Builder

```cpp
bool __fastcall ProcessPublish(const UnicodeString aTopic, const UnicodeString aText);
```

| Methods | Description |
| --- | --- |
| `ProcessPublish` | Reads one publish as if it came from Client. False when the topic does not match Topic or the payload cannot be read. |

## Method details

### ProcessPublish

Reads one publish as if it came from Client. False when the topic does not match Topic or the payload cannot be read.

```pascal
function ProcessPublish(const aTopic, aText: string): Boolean;
```

```cpp
bool __fastcall ProcessPublish(const UnicodeString aTopic, const UnicodeString aText);
```

**Returns:** Boolean

