# TsgcRTCDataChannel

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

## Properties

| Property | Type |
| --- | --- |
| `int BufferedAmount { get; }` | `int` |
| `TsgcRTCDataChannelBufferedCallback BufferedCallback { get; set; }` | [TsgcRTCDataChannelBufferedCallback](TsgcRTCDataChannelBufferedCallback.md) |
| `TsgcRTCDataChannelCloseCallback CloseCallback { get; set; }` | [TsgcRTCDataChannelCloseCallback](TsgcRTCDataChannelCloseCallback.md) |
| `bool HasId { get; }` | `bool` |
| `int Id { get; }` | `int` |
| `string Label_ { get; }` | `string` |
| `int MaxMessageSize { get; set; }` | `int` |
| `int MaxPacketLifeTime { get; }` | `int` |
| `int MaxRetransmits { get; }` | `int` |
| `bool Negotiated { get; }` | `bool` |
| `bool OpenSent { get; set; }` | `bool` |
| `bool Ordered { get; }` | `bool` |
| `int Priority { get; }` | `int` |
| `string Protocol { get; }` | `string` |
| `TsgcRTCDataChannelReliability Reliability { get; }` | [TsgcRTCDataChannelReliability](TsgcRTCDataChannelReliability.md) |
| `int ReliabilityParam { get; }` | `int` |
| `TsgcRTCDataChannelSendCallback SendCallback { get; set; }` | [TsgcRTCDataChannelSendCallback](TsgcRTCDataChannelSendCallback.md) |
| `TsgcRTCDataChannelState State { get; }` | [TsgcRTCDataChannelState](TsgcRTCDataChannelState.md) |

## Events

| Event | Handler |
| --- | --- |
| `OnClose` | `EventHandler` |
| `OnError` | [TsgcRTCDataChannelErrorEvent](TsgcRTCDataChannelErrorEvent.md) |
| `OnMessage` | [TsgcRTCDataChannelTextEvent](TsgcRTCDataChannelTextEvent.md) |
| `OnMessageBinary` | [TsgcRTCDataChannelBinaryEvent](TsgcRTCDataChannelBinaryEvent.md) |
| `OnOpen` | `EventHandler` |

## Methods

| Method | Returns |
| --- | --- |
| `void Close()` | `void` |
| `void DoAssignId(int aId)` | `void` |
| `void DoClosed()` | `void` |
| `void DoClosing()` | `void` |
| `void DoError(string aError)` | `void` |
| `void DoOpen(bool aFireEvent)` | `void` |
| `void DoReceive(int aPPID, byte[] aData)` | `void` |
| `bool Send(string aText)` | `bool` |
| `bool SendBytes(byte[] aBytes)` | `bool` |

