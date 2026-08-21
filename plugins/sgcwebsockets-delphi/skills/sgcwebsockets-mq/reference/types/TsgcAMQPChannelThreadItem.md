# TsgcAMQPChannelThreadItem

kind: class
unit: sgcAMQP_Classes

## Properties

| Delphi | Type |
| --- | --- |
| `Channel: string` | `string` |
| `ChannelClose: TsgcAMQPFramePayload_Method_ChannelClose` | [TsgcAMQPFramePayload_Method_ChannelClose](./TsgcAMQPFramePayload_Method_ChannelClose.md) |
| `Flow: Boolean` | `Boolean` |
| `MethodId: TsgcAMQPMethod` | [TsgcAMQPMethod](./TsgcAMQPMethod.md) |
| `QoS: TsgcAMQPFramePayload_Method_BasicQoS` | [TsgcAMQPFramePayload_Method_BasicQoS](./TsgcAMQPFramePayload_Method_BasicQoS.md) |
| `WaitRequest: TsgcAMQPChannelThreadWaitRequest` | [TsgcAMQPChannelThreadWaitRequest](./TsgcAMQPChannelThreadWaitRequest.md) |
| `Request: TsgcAMQPChannelThreadRequest` | [TsgcAMQPChannelThreadRequest](./TsgcAMQPChannelThreadRequest.md) |
| `MessageContent: TsgcAMQPMessageContent` | [TsgcAMQPMessageContent](./TsgcAMQPMessageContent.md) |
| `ID: String` | `String` |
| `Order: Int64` | `Int64` |

## Events

| Delphi | Type |
| --- | --- |
| `OnException: TsgcAMQPThreadExceptionEvent` | [TsgcAMQPThreadExceptionEvent](./TsgcAMQPThreadExceptionEvent.md) |
| `OnTerminate: TNotifyEvent` | `TNotifyEvent` |

## Methods

```pascal
procedure AddFrame(const aFrame: TsgcAMQPFrame);
procedure Terminate;
```

