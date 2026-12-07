# TsgcDashboardSource_SSE

namespace: esegece.sgcDashboard
assembly: esegece.sgcDashboard.sgcWebSockets
host: none (model, shared by every host)
delphi: TsgcDashboardSource_SSE (unit sgcDashboardWS_Source_SSE)

Add `using esegece.sgcDashboard;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcDashboardWS_Source_SSE

**TsgcDashboardSource_SSE** feeds a KPI card from the server-sent events of a TsgcHTTP1Client. The application starts the stream with **Client.GetSSE(URL)**, which blocks until the stream ends, so it is usually called from a worker thread. While the source is Active and Client is assigned, at run time only, the source installs its own OnSSEMessage handler on the client and keeps the handler that was there before: every chunk is first read into the card and then passed to that previous handler, so the application handler still fires. Setting Active to False, clearing Client or destroying the source restores the previous handler, unless the application replaced it in the meantime. The application handler can still cancel the stream.

OnSSEMessage delivers the raw bytes of the stream as they arrive, so one chunk can hold several events or part of one. The source buffers the chunks, splits them into events at every blank line (LF, CRLF or CR line ends), joins the data: lines of an event with LF, ignores comments and the other fields, and reads the data of every event through ValuePath. An event without data is ignored. The bridge is not part of the Community edition. It needs the sgcDashboardWS packages and sgcWebSockets.

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `bool Active { get; set; }` | `bool` | When False the source ignores every message and restores the previous handler of the client. Default True. |
| `object Card { get; set; }` | `object` | The KPI card to feed: a TsgcVCLKPICard or a TsgcFMXKPICard, any component that implements IsgcDashboardKPIHost. Other components are rejected. |
| `TsgcHTTP1Client Client { get; set; }` | `TsgcHTTP1Client` | The HTTP client whose server-sent events are read. |
| `TsgcDashboardSourceValueEvent OnValue { get; set; }` | [TsgcDashboardSourceValueEvent](../types/TsgcDashboardSourceValueEvent.md) | procedure(Sender: TObject; aValue: Double). A value was read and the card was updated. Main thread on Delphi 2010 and later. |
| `TsgcSSEClient SSEClient { get; set; }` | `TsgcSSEClient` | |
| `string TitlePath { get; set; }` | `string` | When set, copies that JSON value into the Title of the card. |
| `string TrendValuePath { get; set; }` | `string` | When set, copies that JSON value into the TrendValue of the card. |
| `string ValueFormat { get; set; }` | `string` | Format string for the Value text of the card, passed to Format with the number. Default '%.2f'. The output uses the decimal separator of the application locale. |
| `string ValuePath { get; set; }` | `string` | JSON path of the number in every message, for example 'price' or 'data.items[0].value'. A number or a numeric string is accepted, with '.' as the decimal separator whatever the locale. Empty reads the whole message as the number. |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `void Dispose()` | `void` | |
| `int ProcessChunk(string aText)` | `int` | Reads the complete events of one stream chunk as if it came from Client. An incomplete event waits for the next chunk. Returns the number of events whose data gave a value. |
| `bool ProcessEvent(TsgcSSEEvent aEvent)` | `bool` | |
| `void ResetStream()` | `void` | Drops a buffered incomplete event, for example before a new stream starts. |

