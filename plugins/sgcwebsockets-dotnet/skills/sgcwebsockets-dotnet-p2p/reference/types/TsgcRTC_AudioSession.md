# TsgcRTC_AudioSession

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

## Properties

| Property | Type |
| --- | --- |
| `int Channels { get; }` | `int` |
| `int ClockRate { get; }` | `int` |
| `TsgcCodecType CodecType { get; set; }` | [TsgcCodecType](TsgcCodecType.md) |
| `TsgcAudioDecoderBase Decoder { get; set; }` | [TsgcAudioDecoderBase](TsgcAudioDecoderBase.md) |
| `bool Enabled { get; }` | `bool` |
| `TsgcAudioEncoderBase Encoder { get; set; }` | [TsgcAudioEncoderBase](TsgcAudioEncoderBase.md) |
| `int JitterDelay { get; set; }` | `int` |
| `int MTU { get; set; }` | `int` |
| `bool Muted { get; set; }` | `bool` |
| `bool OwnsCodecs { get; set; }` | `bool` |
| `byte PayloadType { get; set; }` | `byte` |
| `TsgcRTP_Session RTPSession { get; }` | `TsgcRTP_Session` |
| `long SSRC { get; }` | `long` |
| `int SampleRate { get; }` | `int` |

## Events

| Event | Handler |
| --- | --- |
| `OnDecodedAudio` | `TsgcAudioPCMEvent` |
| `OnEncodedFrame` | `TsgcRTP_EncodedFrameEvent` |
| `OnPlaybackPCM` | `TsgcAudioPCMEvent` |
| `OnReceivedEncodedFrame` | `TsgcRTP_EncodedFrameEvent` |
| `OnSendRTP` | `TsgcRTP_SendPacketEvent` |

## Methods

| Method | Returns |
| --- | --- |
| `void Dispose()` | `void` |
| `void FeedCapturePCM(byte[] aPCM)` | `void` |
| `TsgcRTP_Stats GetStats()` | [TsgcRTP_Stats](TsgcRTP_Stats.md) |
| `void ProcessIncomingRTCP(byte[] aBytes)` | `void` |
| `void ProcessIncomingRTP(byte[] aBytes)` | `void` |
| `void SendEncodedFrame(byte[] aData, int aSamplesPerChannel)` | `void` |
| `void SendPCM(byte[] aPCM, int aSamplesPerChannel)` | `void` |
| `void Start()` | `void` |
| `void Stop()` | `void` |
| `void Tick()` | `void` |

