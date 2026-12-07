# TsgcSSEEvent

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

## Overview

Event received from a text/event-stream. It is passed to the OnEvent event of TsgcSSEClient and of TsgcSSEParser.

| Name | Type | Description |
| --- | --- | --- |
| `EventType` | `string` | Value of the `event:` field, or `message` when the server does not send one. |
| `Data` | `string` | Value of the `data:` lines. When an event has several data lines, they are joined with a line feed. |
| `Id` | `string` | Last event id known when the event was dispatched. |

The object belongs to the client or the parser and is only valid inside the event handler. Copy the values you need to keep.

## Properties

| Property | Type |
| --- | --- |
| `string Data { get; set; }` | `string` |
| `string EventType { get; set; }` | `string` |
| `string Id { get; set; }` | `string` |

