# TsgcRTC_VideoSession

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

## Properties

| Property | Type |
| --- | --- |
| `bool AutoKeyFrameRequest { get; set; }` | `bool` |
| `int Bitrate { get; set; }` | `int` |
| `int ClockRate { get; }` | `int` |
| `TsgcCodecType CodecType { get; set; }` | [TsgcCodecType](TsgcCodecType.md) |
| `TsgcVideoDecoderBase Decoder { get; set; }` | [TsgcVideoDecoderBase](TsgcVideoDecoderBase.md) |
| `bool Enabled { get; }` | `bool` |
| `TsgcVideoEncoderBase Encoder { get; set; }` | [TsgcVideoEncoderBase](TsgcVideoEncoderBase.md) |
| `int FrameRate { get; set; }` | `int` |
| `int Height { get; set; }` | `int` |
| `int JitterDelay { get; set; }` | `int` |
| `int MTU { get; set; }` | `int` |
| `bool OwnsCodecs { get; set; }` | `bool` |
| `byte PayloadType { get; set; }` | `byte` |
| `TsgcRTP_Session RTPSession { get; }` | `TsgcRTP_Session` |
| `long SSRC { get; }` | `long` |
| `int Width { get; set; }` | `int` |

## Events

| Event | Handler |
| --- | --- |
| `OnDecodedFrame` | `TsgcVideoFrameEvent` |
| `OnEncodedFrame` | `TsgcRTP_EncodedFrameEvent` |
| `OnKeyFrameRequest` | `TsgcRTP_KeyFrameRequestEvent` |
| `OnReceivedEncodedFrame` | `TsgcRTP_EncodedFrameEvent` |
| `OnSendRTP` | `TsgcRTP_SendPacketEvent` |

## Methods

| Method | Returns |
| --- | --- |
| `void Dispose()` | `void` |
| `TsgcRTP_Stats GetStats()` | [TsgcRTP_Stats](TsgcRTP_Stats.md) |
| `void ProcessIncomingRTCP(byte[] aBytes)` | `void` |
| `void ProcessIncomingRTP(byte[] aBytes)` | `void` |
| `void RequestKeyFrame()` | `void` |
| `void SendEncodedFrame(byte[] aData, bool aIsKeyFrame)` | `void` |
| `void SendVideoFrame(TsgcVideoFrame aFrame, bool aForceKeyFrame)` | `void` |
| `void Start()` | `void` |
| `void Stop()` | `void` |
| `void Tick()` | `void` |

