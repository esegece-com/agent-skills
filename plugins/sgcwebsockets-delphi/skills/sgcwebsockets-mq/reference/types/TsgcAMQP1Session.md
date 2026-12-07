# TsgcAMQP1Session

kind: class
unit: sgcAMQP1_Session

## Properties

| Delphi | Type |
| --- | --- |
| `NextOutgoingId: TsgcSerialNumberArithmetic (read-only)` | [TsgcSerialNumberArithmetic](./TsgcSerialNumberArithmetic.md) |
| `OutgoingDeliveryId: TsgcSerialNumberArithmetic (read-only)` | [TsgcSerialNumberArithmetic](./TsgcSerialNumberArithmetic.md) |
| `OutgoingWindow: TsgcSerialNumberArithmetic (read-only)` | [TsgcSerialNumberArithmetic](./TsgcSerialNumberArithmetic.md) |
| `OutgoingDeliveries: TsgcQueue` | [TsgcQueue](./TsgcQueue.md) |
| `WindowSize: Cardinal` | `Cardinal` |
| `CreditSize: Cardinal` | `Cardinal` |
| `RemoteMaxFrameSize: Cardinal` | `Cardinal` |
| `MaxMessageSize: Int64` | `Int64` |
| `Channel: Word` | `Word` |
| `HandleMax: Cardinal` | `Cardinal` |
| `NextIncomingId: TsgcSerialNumberArithmetic` | [TsgcSerialNumberArithmetic](./TsgcSerialNumberArithmetic.md) |
| `IncomingDeliveryId: Int64` | `Int64` |
| `IncomingWindow: TsgcSerialNumberArithmetic` | [TsgcSerialNumberArithmetic](./TsgcSerialNumberArithmetic.md) |
| `SessionState: TsgcAMQP1SessionState (read-only)` | [TsgcAMQP1SessionState](./TsgcAMQP1SessionState.md) |
| `Links: TsgcAMQP1Links` | [TsgcAMQP1Links](./TsgcAMQP1Links.md) |
| `ID: String` | `String` |
| `Order: Int64` | `Int64` |

## Methods

```pascal
procedure AddFrame(const aFrame: TsgcAMQP1Frame);
procedure DoSessionState(const aState: TsgcAMQP1SessionState);
function CreateSenderLink(const aName: string = ''): TsgcAMQP1SenderLink;
function CreateReceiverLink(const aName: string = '') : TsgcAMQP1ReceiverLink;
function CloseLink(const aName: string; const aError: string = ''): Boolean;
function GetMessage(const aLink: string; aTimeout: Integer = 10000) : Boolean;
```

