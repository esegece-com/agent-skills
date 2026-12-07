# TsgcDashboardSource_WebSocket

unit: sgcDashboardWS_Source_WebSocket

Add `sgcDashboardWS_Source_WebSocket` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcDashboardWS_Source_WebSocket

**TsgcDashboardSource_WebSocket** feeds a KPI card from the text messages of a TsgcWebSocketClient. While the source is Active and Client is assigned, at run time only, the source installs its own OnMessage handler on the client and keeps the handler that was there before: every text message is first read into the card and then passed to that previous handler, so the application handler still fires. Setting Active to False, clearing Client or destroying the source restores the previous handler, unless the application replaced it in the meantime. The bridge is not part of the Community edition. It needs the sgcDashboardWS packages and sgcWebSockets.

### Example

```pascal
procedure BindWebSocket;
begin
  WSClient := TsgcWebSocketClient.Create(nil);
  WSClient.URL := 'ws://127.0.0.1:5416';

  // messages look like {"price": 101.25, "change": "+0.4 %"}
  SourceWS := TsgcDashboardSource_WebSocket.Create(nil);
  SourceWS.Client := WSClient;
  SourceWS.Card := CardPrice;
  SourceWS.ValuePath := 'price';
  SourceWS.TrendValuePath := 'change';
  SourceWS.ValueFormat := '%.2f USD';

  WSClient.Active := True;
end;
```

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `Client: TsgcWebSocketClient` | `TsgcWebSocketClient` | `__property TsgcWebSocketClient * Client;` | The WebSocket client whose text messages are read. |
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
function ProcessMessage(const aText: string): Boolean;
```

C++Builder

```cpp
bool __fastcall ProcessMessage(const UnicodeString aText);
```

| Methods | Description |
| --- | --- |
| `ProcessMessage` | Reads one message as if it came from Client. False when it is not valid JSON or ValuePath is not a number. Useful for tests and for messages that arrive by another route. |

## Method details

### ProcessMessage

Reads one message as if it came from Client. False when it is not valid JSON or ValuePath is not a number. Useful for tests and for messages that arrive by another route.

```pascal
function ProcessMessage(const aText: string): Boolean;
```

```cpp
bool __fastcall ProcessMessage(const UnicodeString aText);
```

**Returns:** Boolean

