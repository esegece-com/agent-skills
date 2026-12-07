# TsgcWSMessageFile

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

## Overview

This object is passed as a parameter every time a file protocol event is raised.

#### Properties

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

| Property | Type |
| --- | --- |
| `int BufferSize { get; set; }` | `int` |
| `string Channel { get; set; }` | `string` |
| `string ConnectionId { get; set; }` | `string` |
| `string Data { get; set; }` | `string` |
| `string FileId { get; set; }` | `string` |
| `string FileName { get; set; }` | `string` |
| `long FilePosition { get; set; }` | `long` |
| `long FileSize { get; set; }` | `long` |
| `string Id { get; set; }` | `string` |
| `string Method { get; set; }` | `string` |
| `string QoS { get; set; }` | `string` |
| `string Streaming { get; set; }` | `string` |
| `string Text { get; set; }` | `string` |
| `int ThreadId { get; set; }` | `int` |

## Methods

| Method | Returns |
| --- | --- |
| `void Clear()` | `void` |
| `void Read(string aText)` | `void` |
| `string Write()` | `string` |

