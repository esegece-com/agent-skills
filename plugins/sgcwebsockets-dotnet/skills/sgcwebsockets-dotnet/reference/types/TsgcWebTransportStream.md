# TsgcWebTransportStream

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

## Properties

| Property | Type |
| --- | --- |
| `bool HeaderSent { get; set; }` | `bool` |
| `bool IsClosed { get; }` | `bool` |
| `TsgcWebTransportWriteEvent OnWriteBytes { get; set; }` | [TsgcWebTransportWriteEvent](TsgcWebTransportWriteEvent.md) |
| `TsgcWebTransportSession Session { get; }` | [TsgcWebTransportSession](TsgcWebTransportSession.md) |
| `long StreamId { get; set; }` | `long` |
| `bool Unidirectional { get; }` | `bool` |

## Events

| Event | Handler |
| --- | --- |
| `OnClose` | [TsgcWebTransportNotifyEvent](TsgcWebTransportNotifyEvent.md) |
| `OnData` | `TsgcWebTransportStreamDataEvent` |

## Methods

| Method | Returns |
| --- | --- |
| `void Close()` | `void` |
| `void ReceiveData(byte[] aData)` | `void` |
| `void WriteData(byte[] aData)` | `void` |
| `void WriteData(string aData)` | `void` |

