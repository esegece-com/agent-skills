# TsgcWebTransportSession

kind: class
unit: sgcWebTransport

## Properties

| Delphi | Type |
| --- | --- |
| `SessionId: Int64 (read-only)` | `Int64` |
| `QuarterStreamId: Int64 (read-only)` | `Int64` |
| `StreamCount: Integer (read-only)` | `Integer` |
| `DatagramsSupported: Boolean` | `Boolean` |

## Events

| Delphi | Type |
| --- | --- |
| `OnWriteData: TsgcWebTransportWriteEvent` | [TsgcWebTransportWriteEvent](./TsgcWebTransportWriteEvent.md) |
| `OnSendDatagramData: TsgcWebTransportWriteEvent` | [TsgcWebTransportWriteEvent](./TsgcWebTransportWriteEvent.md) |
| `OnOpenStream: TsgcWebTransportOpenStreamEvent` | [TsgcWebTransportOpenStreamEvent](./TsgcWebTransportOpenStreamEvent.md) |
| `OnStream: TsgcWebTransportStreamEvent` | [TsgcWebTransportStreamEvent](./TsgcWebTransportStreamEvent.md) |
| `OnDatagram: TsgcWebTransportDatagramEvent` | [TsgcWebTransportDatagramEvent](./TsgcWebTransportDatagramEvent.md) |
| `OnClose: TsgcWebTransportNotifyEvent` | [TsgcWebTransportNotifyEvent](./TsgcWebTransportNotifyEvent.md) |

## Methods

```pascal
function OpenStream(aUnidirectional: Boolean): TsgcWebTransportStream;
function AddIncomingStream(aStreamId: Int64; aUnidirectional: Boolean; const aData: TBytes): TsgcWebTransportStream;
function FindStreamById(aStreamId: Int64): TsgcWebTransportStream;
procedure SendDatagram(const aData: TBytes);
procedure DoDatagram(const aData: TBytes);
procedure RemoveStream(const aStream: TsgcWebTransportStream);
procedure Close;
```

