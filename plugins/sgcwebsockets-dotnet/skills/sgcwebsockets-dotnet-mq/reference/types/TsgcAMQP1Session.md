# TsgcAMQP1Session

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

## Properties

| Property | Type |
| --- | --- |
| `int Channel { get; }` | `int` |
| `int CreditSize { get; }` | `int` |
| `int HandleMax { get; }` | `int` |
| `long IncomingDeliveryId { get; }` | `long` |
| `TsgcSerialNumberArithmetic IncomingWindow { get; }` | [TsgcSerialNumberArithmetic](TsgcSerialNumberArithmetic.md) |
| `TsgcAMQP1Links Links { get; }` | [TsgcAMQP1Links](TsgcAMQP1Links.md) |
| `long MaxMessageSize { get; set; }` | `long` |
| `string Name { get; }` | `string` |
| `TsgcSerialNumberArithmetic NextIncomingId { get; }` | [TsgcSerialNumberArithmetic](TsgcSerialNumberArithmetic.md) |
| `TsgcSerialNumberArithmetic NextOutgoingId { get; }` | [TsgcSerialNumberArithmetic](TsgcSerialNumberArithmetic.md) |
| `TsgcAMQP1Deliveries OutgoingDeliveries { get; }` | [TsgcAMQP1Deliveries](TsgcAMQP1Deliveries.md) |
| `TsgcSerialNumberArithmetic OutgoingDeliveryId { get; }` | [TsgcSerialNumberArithmetic](TsgcSerialNumberArithmetic.md) |
| `TsgcSerialNumberArithmetic OutgoingWindow { get; }` | [TsgcSerialNumberArithmetic](TsgcSerialNumberArithmetic.md) |
| `int RemoteMaxFrameSize { get; }` | `int` |
| `TsgcAMQP1SessionState SessionState { get; }` | [TsgcAMQP1SessionState](TsgcAMQP1SessionState.md) |
| `int WindowSize { get; }` | `int` |

## Methods

| Method | Returns |
| --- | --- |
| `void AddFrame(TsgcAMQP1Frame aFrame)` | `void` |
| `bool CloseLink(string aName, string aError)` | `bool` |
| `TsgcAMQP1ReceiverLink CreateReceiverLink(string aName)` | [TsgcAMQP1ReceiverLink](TsgcAMQP1ReceiverLink.md) |
| `TsgcAMQP1SenderLink CreateSenderLink(string aName)` | [TsgcAMQP1SenderLink](TsgcAMQP1SenderLink.md) |
| `void DoSessionState(TsgcAMQP1SessionState aState)` | `void` |
| `bool GetMessage(string aLink, int aTimeout)` | `bool` |

