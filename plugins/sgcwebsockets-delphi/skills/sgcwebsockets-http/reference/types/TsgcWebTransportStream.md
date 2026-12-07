# TsgcWebTransportStream

kind: class
unit: sgcWebTransport

## Properties

| Delphi | Type |
| --- | --- |
| `Session: TsgcWebTransportSession (read-only)` | [TsgcWebTransportSession](./TsgcWebTransportSession.md) |
| `StreamId: Int64` | `Int64` |
| `Unidirectional: Boolean (read-only)` | `Boolean` |
| `HeaderSent: Boolean` | `Boolean` |

## Events

| Delphi | Type |
| --- | --- |
| `OnWriteBytes: TsgcWebTransportWriteEvent` | [TsgcWebTransportWriteEvent](./TsgcWebTransportWriteEvent.md) |
| `OnData: TsgcWebTransportStreamDataEvent` | [TsgcWebTransportStreamDataEvent](./TsgcWebTransportStreamDataEvent.md) |
| `OnClose: TsgcWebTransportNotifyEvent` | [TsgcWebTransportNotifyEvent](./TsgcWebTransportNotifyEvent.md) |

## Methods

```pascal
procedure WriteData(const aData: TBytes);
procedure WriteData(const aData: string);
procedure ReceiveData(const aData: TBytes);
procedure Close;
```

