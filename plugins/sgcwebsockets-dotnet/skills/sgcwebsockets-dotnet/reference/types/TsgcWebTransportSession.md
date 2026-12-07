# TsgcWebTransportSession

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

## Properties

| Property | Type |
| --- | --- |
| `bool DatagramsSupported { get; set; }` | `bool` |
| `TsgcWebTransportOpenStreamEvent OnOpenStream { get; set; }` | [TsgcWebTransportOpenStreamEvent](TsgcWebTransportOpenStreamEvent.md) |
| `TsgcWebTransportWriteEvent OnSendDatagramData { get; set; }` | [TsgcWebTransportWriteEvent](TsgcWebTransportWriteEvent.md) |
| `TsgcWebTransportWriteEvent OnWriteData { get; set; }` | [TsgcWebTransportWriteEvent](TsgcWebTransportWriteEvent.md) |
| `long QuarterStreamId { get; }` | `long` |
| `long SessionId { get; }` | `long` |
| `int StreamCount { get; }` | `int` |

## Events

| Event | Handler |
| --- | --- |
| `OnClose` | [TsgcWebTransportNotifyEvent](TsgcWebTransportNotifyEvent.md) |
| `OnDatagram` | [TsgcWebTransportDatagramEvent](TsgcWebTransportDatagramEvent.md) |
| `OnStream` | [TsgcWebTransportStreamEvent](TsgcWebTransportStreamEvent.md) |

## Methods

| Method | Returns |
| --- | --- |
| `TsgcWebTransportStream AddIncomingStream(long aStreamId, bool aUnidirectional, byte[] aData)` | [TsgcWebTransportStream](TsgcWebTransportStream.md) |
| `void Close()` | `void` |
| `void DoDatagram(byte[] aData)` | `void` |
| `TsgcWebTransportStream FindStreamById(long aStreamId)` | [TsgcWebTransportStream](TsgcWebTransportStream.md) |
| `TsgcWebTransportStream OpenStream(bool aUnidirectional)` | [TsgcWebTransportStream](TsgcWebTransportStream.md) |
| `void RemoveStream(TsgcWebTransportStream aStream)` | `void` |
| `void SendDatagram(byte[] aData)` | `void` |

