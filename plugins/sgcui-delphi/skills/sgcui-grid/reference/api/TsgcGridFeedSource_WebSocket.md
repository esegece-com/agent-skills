# TsgcGridFeedSource_WebSocket

unit: sgcGridWS_Source_WebSocket

Add `sgcGridWS_Source_WebSocket` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

A TsgcGridFeedSource that reads the messages of a TsgcWebSocketClient of sgcWebSockets, in the unit sgcGridWS_Source_WebSocket.

While the source is Active and Client is assigned, at run time, it installs its own OnMessage handler on the client and keeps the handler that was there before: every text message is first applied to the grid and then passed to the previous handler, so the application handler still fires. Setting Active to False, clearing Client or destroying the source restores the previous handler.

This feature is part of the sgcGridWS bridge: the units need the sgcWebSockets sources or packages, and the Community edition does not include it.

### Example

```pascal
uses
  Windows, SysUtils, Classes, Forms,
  sgcWebSocket, sgcWebSocket_Protocols, sgcHTTP, sgcHTML_AI,
  sgcGrid_Columns, sgcGrid_VCL, sgcGridWS_Source, sgcGridWS_Source_WebSocket,
  sgcGridWS_Source_MQTT, sgcGridWS_Source_SSE, sgcGridWS_AI;

function FeedFromWebSocket(Grid: TsgcVCLGrid; Client: TsgcWebSocketClient)
  : TsgcGridFeedSource_WebSocket;
begin
  // messages such as {"quotes":[{"symbol":"MSFT","quote":{"last":412.5}}]}
  Result := TsgcGridFeedSource_WebSocket.Create(Grid.Owner);
  Result.Grid := Grid;
  Result.RowsPath := 'quotes';
  Result.KeyPath := 'symbol';
  Result.Fields.Add('Symbol=symbol');
  Result.Fields.Add('Price=quote.last');
  Result.Fields.Add('Volume'); // same-named path
  Result.DeletePath := 'removed';
  Result.Client := Client;
  Client.URL := 'wss://quotes.example.com/stream';
  Client.Active := True;
end;
```

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `Client: TsgcWebSocketClient` | `TsgcWebSocketClient` | `__property TsgcWebSocketClient * Client;` | The WebSocket client. |
| `GridData: TsgcGridData` | [TsgcGridData](../types/TsgcGridData.md) | `__property TsgcGridData * GridData;` | A data to write to instead of a grid. Public; wins over Grid. |
| `Active: Boolean` | `Boolean` | `__property bool Active;` | False ignores every message. True by default. |
| `DeletePath: string` | `string` | `__property UnicodeString DeletePath;` | A boolean path in the row object: true, a non zero number or the string true deletes the row of the key. |
| `Fields: TStrings` | `TStrings` | `__property TStrings * Fields;` | One FieldName=json.path per line, such as Price=quote.last or Bid=book.bid[0]. A line without = reads the same-named path. Empty: every column is read from the path named like its FieldName. |
| `Grid: TComponent` | `TComponent` | `__property TComponent * Grid;` | The grid to write to. |
| `KeyPath: string` | `string` | `__property UnicodeString KeyPath;` | The path of the row key inside a row object, for example symbol or id.value. A row without a key is skipped and reported through OnError. |
| `MaxRowsPerMessage: Integer` | `Integer` | `__property int MaxRowsPerMessage;` | The most rows applied from one message (10000); 0 no limit. The extra rows are dropped and reported. |
| `RowsPath: string` | `string` | `__property UnicodeString RowsPath;` | The path of the rows inside a message: an array of row objects or one row object. Empty: the message itself is one row or an array of rows. |

## Events

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `OnError: TsgcGridFeedErrorEvent` | [TsgcGridFeedErrorEvent](../types/TsgcGridFeedErrorEvent.md) | `__property TsgcGridFeedErrorEvent OnError;` | A message or a row could not be applied. |
| `OnRow: TsgcGridFeedRowEvent` | [TsgcGridFeedRowEvent](../types/TsgcGridFeedRowEvent.md) | `__property TsgcGridFeedRowEvent OnRow;` | Accept or skip the row of a key. |

## Methods

Delphi

```pascal
function ProcessMessage(const aText: string): Integer;
function ResolveGridData: TsgcGridData;
```

C++Builder

```cpp
int __fastcall ProcessMessage(const UnicodeString aText);
TsgcGridData * __fastcall ResolveGridData();
```

| Methods | Description |
| --- | --- |
| `ProcessMessage` | Applies a message by hand and returns the number of rows applied. |

## Method details

### ProcessMessage

Applies a message by hand and returns the number of rows applied.

```pascal
function ProcessMessage(const aText: string): Integer;
```

```cpp
int __fastcall ProcessMessage(const UnicodeString aText);
```

**Returns:** Integer

