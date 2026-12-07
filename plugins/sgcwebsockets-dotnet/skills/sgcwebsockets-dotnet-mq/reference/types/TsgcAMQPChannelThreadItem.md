# TsgcAMQPChannelThreadItem

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

## Properties

| Property | Type |
| --- | --- |
| `string Channel { get; set; }` | `string` |
| `TsgcAMQPFramePayload_Method_ChannelClose ChannelClose { get; set; }` | [TsgcAMQPFramePayload_Method_ChannelClose](TsgcAMQPFramePayload_Method_ChannelClose.md) |
| `bool Flow { get; set; }` | `bool` |
| `string ID { get; set; }` | `string` |
| `TsgcAMQPMessageContent MessageContent { get; set; }` | [TsgcAMQPMessageContent](TsgcAMQPMessageContent.md) |
| `TsgcAMQPMethod MethodId { get; set; }` | [TsgcAMQPMethod](TsgcAMQPMethod.md) |
| `TsgcAMQPFramePayload_Method_BasicQoS QoS { get; set; }` | [TsgcAMQPFramePayload_Method_BasicQoS](TsgcAMQPFramePayload_Method_BasicQoS.md) |
| `TsgcAMQPChannelThreadRequest Request { get; }` | `TsgcAMQPChannelThreadRequest` |
| `TsgcAMQPChannelThreadWaitRequest WaitRequest { get; }` | `TsgcAMQPChannelThreadWaitRequest` |

## Events

| Event | Handler |
| --- | --- |
| `OnException` | `TsgcAMQPThreadExceptionEvent` |
| `OnTerminate` | `EventHandler` |

