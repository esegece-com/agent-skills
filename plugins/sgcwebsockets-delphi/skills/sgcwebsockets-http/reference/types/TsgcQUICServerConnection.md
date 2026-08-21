# TsgcQUICServerConnection

kind: class
unit: sgcQUIC_Server

## Properties

| Delphi | Type |
| --- | --- |
| `SSL: PSSL` | `PSSL` |
| `Stream: PSSL` | `PSSL` |
| `PeerIP: string` | `string` |
| `PeerPort: Word` | `Word` |
| `Connected: Boolean` | `Boolean` |
| `ConnectNotified: Boolean` | `Boolean` |
| `DefaultStreamAdopted: Boolean` | `Boolean` |
| `CreatedAt: TDateTime (read-only)` | `TDateTime` |
| `Streams: TObjectList<TsgcQUICServerStream> (read-only)` | `TObjectList` |

## Methods

```pascal
function AddStream(aSSL: PSSL; aStreamId: Int64; aUnidirectional, aIncoming: Boolean): TsgcQUICServerStream;
function FindStreamById(aStreamId: Int64): TsgcQUICServerStream;
procedure RemoveStream(const aStream: TsgcQUICServerStream);
```

