# TsgcDashboardSource_SSE

unit: sgcDashboardWS_Source_SSE

Add `sgcDashboardWS_Source_SSE` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcDashboardWS_Source_SSE

**TsgcDashboardSource_SSE** feeds a KPI card from the server-sent events of a TsgcHTTP1Client. The application starts the stream with **Client.GetSSE(URL)**, which blocks until the stream ends, so it is usually called from a worker thread. While the source is Active and Client is assigned, at run time only, the source installs its own OnSSEMessage handler on the client and keeps the handler that was there before: every chunk is first read into the card and then passed to that previous handler, so the application handler still fires. Setting Active to False, clearing Client or destroying the source restores the previous handler, unless the application replaced it in the meantime. The application handler can still cancel the stream.

OnSSEMessage delivers the raw bytes of the stream as they arrive, so one chunk can hold several events or part of one. The source buffers the chunks, splits them into events at every blank line (LF, CRLF or CR line ends), joins the data: lines of an event with LF, ignores comments and the other fields, and reads the data of every event through ValuePath. An event without data is ignored. The bridge is not part of the Community edition. It needs the sgcDashboardWS packages and sgcWebSockets.

### Example

```pascal
procedure BindSSE;
begin
  HTTP := TsgcHTTP1Client.Create(nil);

  // events look like  data: {"cpu": {"load": 37.5}}
  SourceSSE := TsgcDashboardSource_SSE.Create(nil);
  SourceSSE.Client := HTTP;
  SourceSSE.Card := CardLoad;
  SourceSSE.ValuePath := 'cpu.load';
  SourceSSE.ValueFormat := '%.0f %%';
  // GetSSE blocks until the stream ends, call it from a worker thread:
  // HTTP.GetSSE('https://www.example.com/stream');
end;
```

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `Client: TsgcHTTP1Client` | `TsgcHTTP1Client` | `__property TsgcHTTP1Client * Client;` | The HTTP client whose server-sent events are read. |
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
function ProcessChunk(const aText: string): Integer;
procedure ResetStream;
```

C++Builder

```cpp
int __fastcall ProcessChunk(const UnicodeString aText);
void __fastcall ResetStream();
```

| Methods | Description |
| --- | --- |
| `ProcessChunk` | Reads the complete events of one stream chunk as if it came from Client. An incomplete event waits for the next chunk. Returns the number of events whose data gave a value. |
| `ResetStream` | Drops a buffered incomplete event, for example before a new stream starts. |

## Method details

### ProcessChunk

Reads the complete events of one stream chunk as if it came from Client. An incomplete event waits for the next chunk. Returns the number of events whose data gave a value.

```pascal
function ProcessChunk(const aText: string): Integer;
```

```cpp
int __fastcall ProcessChunk(const UnicodeString aText);
```

**Returns:** Integer

### ResetStream

Drops a buffered incomplete event, for example before a new stream starts.

```pascal
procedure ResetStream;
```

```cpp
void __fastcall ResetStream();
```

