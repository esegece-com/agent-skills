# TsgcDiagramWSStatusSource

unit: sgcDiagramWS_Status

Add `sgcDiagramWS_Status` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

TsgcDiagramWSStatusSource (unit sgcDiagramWS_Status, package sgcDiagramWS) feeds a TsgcDiagramStatusBinding from an sgcWebSockets client. Every message of Client is read as JSON and its values are pushed into Binding with SetValue. It needs sgcWebSockets and is part of the Registered edition (SGC_DIAGRAM_ADVANCED).

| Client | Messages read |
| --- | --- |
| TsgcWebSocketClient | Every text message. |
| TsgcWSPClient_MQTT | Every publish whose topic matches Topic, with the MQTT wildcards + and #; an empty Topic reads every publish. The source does not subscribe: the application subscribes the topics. |
| TsgcHTTP1Client | The data: lines of every server-sent event. The application starts the stream with Client.GetSSE. |

Other components are rejected with EsgcDiagramWSStatus. While the source is Active it installs its own handler on the message event of Client and keeps the handler that was there before: every message is first read into Binding, then passed to the application handler, which still fires. Setting Active to False, clearing Client or destroying the source restores the previous handler.

### Example

```pascal
uses
  sgcWebSocket, sgcDiagram_Status, sgcDiagramWS_Status;

procedure TfrmMain.FormCreate(Sender: TObject);
begin
  // messages such as {"id": "router1", "state": "down"}
  sgcDiagramWSStatusSource1.Binding := sgcDiagramStatusBinding1;
  sgcDiagramWSStatusSource1.Client := sgcWebSocketClient1;
  sgcDiagramWSStatusSource1.Mode := wsmPaths;
  sgcDiagramWSStatusSource1.KeyPath := 'id';
  sgcDiagramWSStatusSource1.ValuePath := 'state';
  sgcWebSocketClient1.URL := 'wss://monitor.example.com/status';
  sgcWebSocketClient1.Active := True;
end;
```

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `Active: Boolean` | `Boolean` | `__property bool Active;` | True by default. False ignores every message. |
| `Binding: TsgcDiagramStatusBinding` | [TsgcDiagramStatusBinding](../types/TsgcDiagramStatusBinding.md) | `__property TsgcDiagramStatusBinding * Binding;` | The TsgcDiagramStatusBinding that receives the values. |
| `Client: TComponent` | `TComponent` | `__property TComponent * Client;` | A TsgcWebSocketClient, TsgcWSPClient_MQTT or TsgcHTTP1Client. |
| `FieldPath: string` | `string` | `__property UnicodeString FieldPath;` | wsmPaths. The JSON path of the field name; empty: the name of the value node (state for the ValuePath data.state). |
| `KeyPath: string` | `string` | `__property UnicodeString KeyPath;` | wsmPaths. The JSON path of the key, for example id or device.name. |
| `Mode: TsgcDiagramWSStatusMode` | [TsgcDiagramWSStatusMode](../types/TsgcDiagramWSStatusMode.md) | `__property TsgcDiagramWSStatusMode Mode;` | wsmPaths (default): one message is one value, found with the paths below. wsmObject: the message, or the node at ValuePath, is an object of keys, each an object of fields and values. |
| `Topic: string` | `string` | `__property UnicodeString Topic;` | MQTT topic filter. |
| `ValuePath: string` | `string` | `__property UnicodeString ValuePath;` | The JSON path of the value; empty: the whole message. |

## Events

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `OnMessage: TsgcDiagramWSStatusMessageEvent` | [TsgcDiagramWSStatusMessageEvent](../types/TsgcDiagramWSStatusMessageEvent.md) | `__property TsgcDiagramWSStatusMessageEvent OnMessage;` | Fires for every message before it is read, in the thread of the client. Set aHandled to True to skip the built-in reading. |

## Methods

Delphi

```pascal
function ProcessMessage(const aText: string): Boolean;
function ProcessPublish(const aTopic, aText: string): Boolean;
function ProcessChunk(const aText: string): Integer;
procedure ResetStream;
```

C++Builder

```cpp
bool __fastcall ProcessMessage(const UnicodeString aText);
bool __fastcall ProcessPublish(const UnicodeString aTopic, const UnicodeString aText);
int __fastcall ProcessChunk(const UnicodeString aText);
void __fastcall ResetStream();
```

| Methods | Description |
| --- | --- |
| `ProcessMessage` | Reads one message as if it came from a WebSocket client. False when nothing was read. |
| `ProcessPublish` | Reads one MQTT publish. |
| `ProcessChunk` | Reads the complete server-sent events of a chunk and returns how many; an incomplete event waits for the next chunk. |
| `ResetStream` | Drops a buffered incomplete server-sent event. |

## Method details

### ProcessMessage

Reads one message as if it came from a WebSocket client. False when nothing was read.

```pascal
function ProcessMessage(const aText: string): Boolean;
```

```cpp
bool __fastcall ProcessMessage(const UnicodeString aText);
```

### ProcessPublish

Reads one MQTT publish.

```pascal
function ProcessPublish(const aTopic, aText: string): Boolean;
```

```cpp
bool __fastcall ProcessPublish(const UnicodeString aTopic, const UnicodeString aText);
```

### ProcessChunk

Reads the complete server-sent events of a chunk and returns how many; an incomplete event waits for the next chunk.

```pascal
function ProcessChunk(const aText: string): Integer;
```

```cpp
int __fastcall ProcessChunk(const UnicodeString aText);
```

### ResetStream

Drops a buffered incomplete server-sent event.

```pascal
procedure ResetStream;
```

```cpp
void __fastcall ResetStream();
```

