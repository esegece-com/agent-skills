# TsgcWSMessageFile

kind: class
unit: sgcWebSocket_Protocol_Files_Message

## Overview

This object is passed as a parameter every time a file protocol event is raised.

**Properties**

- BufferSize: default size of the packet.
- Channel: if specified, this file will only be sent to clients subscribed to specific channel.
- Method: internal method.
- FileId: identifier of a file; it is unique for all files received/sent.
- Data: user custom data. Here the user can set whatever text.
- FileName: name of the file.
- FilePosition: file position in bytes.
- FileSize: Total file size in bytes.
- Id: identifier of a packet; it is unique for every packet.
- QoS: quality of service of the message.
- Streaming: for internal use.
- Text: for internal use.

## Properties

| Delphi | Type |
| --- | --- |
| `BufferSize: Integer` | `Integer` |
| `Channel: String` | `String` |
| `Method: String` | `String` |
| `FileId: String` | `String` |
| `Data: string` | `string` |
| `FileName: String` | `String` |
| `FilePosition: Int64` | `Int64` |
| `FileSize: Int64` | `Int64` |
| `Id: string` | `string` |
| `QoS: string` | `string` |
| `Streaming: string` | `string` |
| `Text: String` | `String` |
| `ConnectionId: string` | `string` |
| `ThreadId: cardinal` | `cardinal` |

## Methods

```pascal
procedure Read(const aText: String);
function Write: string;
procedure Clear;
```

