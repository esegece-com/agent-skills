# TsgcRTCTrack

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

## Properties

| Property | Type |
| --- | --- |
| `TsgcAudioDecoderBase AudioDecoder { get; set; }` | [TsgcAudioDecoderBase](TsgcAudioDecoderBase.md) |
| `TsgcAudioEncoderBase AudioEncoder { get; set; }` | [TsgcAudioEncoderBase](TsgcAudioEncoderBase.md) |
| `TsgcRTC_AudioSession AudioSession { get; }` | [TsgcRTC_AudioSession](TsgcRTC_AudioSession.md) |
| `TsgcCodecType Codec { get; }` | [TsgcCodecType](TsgcCodecType.md) |
| `bool Enabled { get; set; }` | `bool` |
| `bool Ended { get; }` | `bool` |
| `bool IsLocal { get; }` | `bool` |
| `TsgcRTCTrackKind Kind { get; }` | [TsgcRTCTrackKind](TsgcRTCTrackKind.md) |
| `string Mid { get; }` | `string` |
| `byte PayloadType { get; }` | `byte` |
| `long RemoteSSRC { get; set; }` | `long` |
| `long SSRC { get; }` | `long` |
| `string StreamId { get; set; }` | `string` |
| `string TrackId { get; set; }` | `string` |
| `TsgcRTCTransceiver Transceiver { get; }` | [TsgcRTCTransceiver](TsgcRTCTransceiver.md) |
| `TsgcVideoDecoderBase VideoDecoder { get; set; }` | [TsgcVideoDecoderBase](TsgcVideoDecoderBase.md) |
| `TsgcVideoEncoderBase VideoEncoder { get; set; }` | [TsgcVideoEncoderBase](TsgcVideoEncoderBase.md) |
| `TsgcRTC_VideoSession VideoSession { get; }` | [TsgcRTC_VideoSession](TsgcRTC_VideoSession.md) |

## Events

| Event | Handler |
| --- | --- |
| `OnAudio` | [TsgcRTCTrackAudioEvent](TsgcRTCTrackAudioEvent.md) |
| `OnEncodedFrame` | [TsgcRTCTrackEncodedFrameEvent](TsgcRTCTrackEncodedFrameEvent.md) |
| `OnEnded` | `EventHandler` |
| `OnVideoFrame` | [TsgcRTCTrackVideoFrameEvent](TsgcRTCTrackVideoFrameEvent.md) |

## Methods

| Method | Returns |
| --- | --- |
| `TsgcRTP_Stats GetStats()` | [TsgcRTP_Stats](TsgcRTP_Stats.md) |
| `void RequestKeyFrame()` | `void` |
| `void SendEncodedFrame(byte[] aData, bool aIsKeyFrame)` | `void` |
| `void SendPCM(byte[] aPCM, int aSamplesPerChannel)` | `void` |
| `void SendVideoFrame(TsgcVideoFrame aFrame, bool aForceKeyFrame)` | `void` |

