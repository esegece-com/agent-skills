# TsgcGridFeedSource_SSE

unit: sgcGridWS_Source_SSE

Add `sgcGridWS_Source_SSE` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

A TsgcGridFeedSource that reads the messages of the server-sent events of a TsgcHTTP1Client of sgcWebSockets, in the unit sgcGridWS_Source_SSE.

While the source is Active and Client is assigned, at run time, it installs its own OnSSEMessage handler on the client and keeps the handler that was there before: every stream chunk is first applied to the grid and then passed to the previous handler, so the application handler still fires. Setting Active to False, clearing Client or destroying the source restores the previous handler. The chunks are split into events: data lines are joined, an empty line ends the event, and an event can span chunks. The application starts the stream with Client.GetSSE.

This feature is part of the sgcGridWS bridge: the units need the sgcWebSockets sources or packages, and the Community edition does not include it.

### Example

```pascal
uses
  Windows, SysUtils, Classes, Forms,
  sgcWebSocket, sgcWebSocket_Protocols, sgcHTTP, sgcHTML_AI,
  sgcGrid_Columns, sgcGrid_VCL, sgcGridWS_Source, sgcGridWS_Source_WebSocket,
  sgcGridWS_Source_MQTT, sgcGridWS_Source_SSE, sgcGridWS_AI;

function FeedFromSSE(Grid: TsgcVCLGrid; HTTP: TsgcHTTP1Client)
  : TsgcGridFeedSource_SSE;
begin
  Result := TsgcGridFeedSource_SSE.Create(Grid.Owner);
  Result.Grid := Grid;
  Result.KeyPath := 'orderId';
  Result.Client := HTTP;
  // the application starts the stream
  HTTP.GetSSE('https://api.example.com/orders/stream');
end;
```

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `Client: TsgcHTTP1Client` | `TsgcHTTP1Client` | `__property TsgcHTTP1Client * Client;` | The HTTP client. |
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
function ProcessChunk(const aText: string): Integer;
procedure ResetStream;
function ResolveGridData: TsgcGridData;
```

C++Builder

```cpp
int __fastcall ProcessChunk(const UnicodeString aText);
void __fastcall ResetStream();
TsgcGridData * __fastcall ResolveGridData();
```

| Methods | Description |
| --- | --- |
| `ProcessChunk` | Applies a chunk of the stream by hand. |
| `ResetStream` | Drops a partly received event. |

## Method details

### ProcessChunk

Applies a chunk of the stream by hand.

```pascal
function ProcessChunk(const aText: string): Integer;
```

```cpp
int __fastcall ProcessChunk(const UnicodeString aText);
```

**Returns:** Integer

### ResetStream

Drops a partly received event.

```pascal
procedure ResetStream;
```

```cpp
void __fastcall ResetStream();
```

