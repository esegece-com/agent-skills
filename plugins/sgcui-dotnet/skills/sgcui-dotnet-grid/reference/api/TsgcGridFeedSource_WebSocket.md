# TsgcGridFeedSource_WebSocket

namespace: esegece.sgcGrid
assembly: esegece.sgcGrid.sgcWebSockets
host: none (model, shared by every host)
delphi: TsgcGridFeedSource_WebSocket (unit sgcGridWS_Source_WebSocket)

Add `using esegece.sgcGrid;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Overview

A TsgcGridFeedSource that reads the messages of a TsgcWebSocketClient of sgcWebSockets, in the unit sgcGridWS_Source_WebSocket.

While the source is Active and Client is assigned, at run time, it installs its own OnMessage handler on the client and keeps the handler that was there before: every text message is first applied to the grid and then passed to the previous handler, so the application handler still fires. Setting Active to False, clearing Client or destroying the source restores the previous handler.

This feature is part of the sgcGridWS bridge: the units need the sgcWebSockets sources or packages, and the Community edition does not include it.

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `bool Active { get; set; }` | `bool` | False ignores every message. True by default. |
| `TsgcWebSocketClient Client { get; set; }` | `TsgcWebSocketClient` | The WebSocket client. |
| `string DeletePath { get; set; }` | `string` | A boolean path in the row object: true, a non zero number or the string true deletes the row of the key. |
| `List<string> Fields { get; set; }` | `List<string>` | One FieldName=json.path per line, such as Price=quote.last or Bid=book.bid[0]. A line without = reads the same-named path. Empty: every column is read from the path named like its FieldName. |
| `object Grid { get; set; }` | `object` | The grid to write to. |
| `TsgcGridData GridData { get; set; }` | [TsgcGridData](../types/TsgcGridData.md) | A data to write to instead of a grid. Public; wins over Grid. |
| `string KeyPath { get; set; }` | `string` | The path of the row key inside a row object, for example symbol or id.value. A row without a key is skipped and reported through OnError. |
| `int MaxRowsPerMessage { get; set; }` | `int` | The most rows applied from one message (10000); 0 no limit. The extra rows are dropped and reported. |
| `TsgcGridFeedErrorEvent OnError { get; set; }` | [TsgcGridFeedErrorEvent](../types/TsgcGridFeedErrorEvent.md) | A message or a row could not be applied. |
| `TsgcGridFeedRowEvent OnRow { get; set; }` | [TsgcGridFeedRowEvent](../types/TsgcGridFeedRowEvent.md) | Accept or skip the row of a key. |
| `string RowsPath { get; set; }` | `string` | The path of the rows inside a message: an array of row objects or one row object. Empty: the message itself is one row or an array of rows. |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `void Dispose()` | `void` | |
| `int ProcessMessage(string aText)` | `int` | Applies a message by hand and returns the number of rows applied. |
| `TsgcGridData ResolveGridData()` | [TsgcGridData](../types/TsgcGridData.md) | |

