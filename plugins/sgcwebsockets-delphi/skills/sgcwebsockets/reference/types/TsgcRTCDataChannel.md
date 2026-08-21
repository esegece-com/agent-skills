# TsgcRTCDataChannel

kind: class
unit: sgcP2P_DataChannel

## Properties

| Delphi | Type |
| --- | --- |
| `Id: Integer (read-only)` | `Integer` |
| `HasId: Boolean (read-only)` | `Boolean` |
| `Label_: string (read-only)` | `string` |
| `Protocol: string (read-only)` | `string` |
| `Ordered: Boolean (read-only)` | `Boolean` |
| `MaxRetransmits: Integer (read-only)` | `Integer` |
| `MaxPacketLifeTime: Integer (read-only)` | `Integer` |
| `Negotiated: Boolean (read-only)` | `Boolean` |
| `Priority: Word (read-only)` | `Word` |
| `State: TsgcRTCDataChannelState (read-only)` | [TsgcRTCDataChannelState](./TsgcRTCDataChannelState.md) |
| `BufferedAmount: Cardinal (read-only)` | `Cardinal` |
| `Reliability: TsgcRTCDataChannelReliability (read-only)` | [TsgcRTCDataChannelReliability](./TsgcRTCDataChannelReliability.md) |
| `ReliabilityParam: Cardinal (read-only)` | `Cardinal` |
| `MaxMessageSize: Cardinal` | `Cardinal` |
| `OpenSent: Boolean` | `Boolean` |
| `SendCallback: TsgcRTCDataChannelSendCallback` | [TsgcRTCDataChannelSendCallback](./TsgcRTCDataChannelSendCallback.md) |
| `CloseCallback: TsgcRTCDataChannelCloseCallback` | [TsgcRTCDataChannelCloseCallback](./TsgcRTCDataChannelCloseCallback.md) |
| `BufferedCallback: TsgcRTCDataChannelBufferedCallback` | [TsgcRTCDataChannelBufferedCallback](./TsgcRTCDataChannelBufferedCallback.md) |

## Events

| Delphi | Type |
| --- | --- |
| `OnOpen: TNotifyEvent` | `TNotifyEvent` |
| `OnMessage: TsgcRTCDataChannelTextEvent` | [TsgcRTCDataChannelTextEvent](./TsgcRTCDataChannelTextEvent.md) |
| `OnMessageBinary: TsgcRTCDataChannelBinaryEvent` | [TsgcRTCDataChannelBinaryEvent](./TsgcRTCDataChannelBinaryEvent.md) |
| `OnClose: TNotifyEvent` | `TNotifyEvent` |
| `OnError: TsgcRTCDataChannelErrorEvent` | [TsgcRTCDataChannelErrorEvent](./TsgcRTCDataChannelErrorEvent.md) |

## Methods

```pascal
function Send(const aText: string): Boolean;
function SendBytes(const aBytes: TBytes): Boolean;
procedure Close;
procedure DoAssignId(aId: Integer);
procedure DoOpen(aFireEvent: Boolean);
procedure DoClosing;
procedure DoClosed;
procedure DoReceive(aPPID: Cardinal; const aData: TBytes);
procedure DoError(const aError: string);
```

