# TsgcRTCTrack

kind: class
unit: sgcP2P_RTC_Media

## Properties

| Delphi | Type |
| --- | --- |
| `Kind: TsgcRTCTrackKind (read-only)` | [TsgcRTCTrackKind](./TsgcRTCTrackKind.md) |
| `Codec: TsgcCodecType (read-only)` | [TsgcCodecType](./TsgcCodecType.md) |
| `PayloadType: Byte (read-only)` | `Byte` |
| `SSRC: Cardinal (read-only)` | `Cardinal` |
| `RemoteSSRC: Cardinal` | `Cardinal` |
| `TrackId: string` | `string` |
| `StreamId: string` | `string` |
| `Mid: string (read-only)` | `string` |
| `IsLocal: Boolean (read-only)` | `Boolean` |
| `Enabled: Boolean` | `Boolean` |
| `Ended: Boolean (read-only)` | `Boolean` |
| `Transceiver: TsgcRTCTransceiver (read-only)` | [TsgcRTCTransceiver](./TsgcRTCTransceiver.md) |
| `AudioSession: TsgcRTC_AudioSession (read-only)` | [TsgcRTC_AudioSession](./TsgcRTC_AudioSession.md) |
| `VideoSession: TsgcRTC_VideoSession (read-only)` | [TsgcRTC_VideoSession](./TsgcRTC_VideoSession.md) |
| `AudioEncoder: TsgcAudioEncoderBase` | [TsgcAudioEncoderBase](./TsgcAudioEncoderBase.md) |
| `AudioDecoder: TsgcAudioDecoderBase` | [TsgcAudioDecoderBase](./TsgcAudioDecoderBase.md) |
| `VideoEncoder: TsgcVideoEncoderBase` | [TsgcVideoEncoderBase](./TsgcVideoEncoderBase.md) |
| `VideoDecoder: TsgcVideoDecoderBase` | [TsgcVideoDecoderBase](./TsgcVideoDecoderBase.md) |

## Events

| Delphi | Type |
| --- | --- |
| `OnAudio: TsgcRTCTrackAudioEvent` | [TsgcRTCTrackAudioEvent](./TsgcRTCTrackAudioEvent.md) |
| `OnVideoFrame: TsgcRTCTrackVideoFrameEvent` | [TsgcRTCTrackVideoFrameEvent](./TsgcRTCTrackVideoFrameEvent.md) |
| `OnEncodedFrame: TsgcRTCTrackEncodedFrameEvent` | [TsgcRTCTrackEncodedFrameEvent](./TsgcRTCTrackEncodedFrameEvent.md) |
| `OnEnded: TNotifyEvent` | `TNotifyEvent` |

## Methods

```pascal
procedure SendPCM(const aPCM: TBytes; aSamplesPerChannel: Integer);
procedure SendVideoFrame(const aFrame: TsgcVideoFrame; aForceKeyFrame: Boolean = False);
procedure SendEncodedFrame(const aData: TBytes; aIsKeyFrame: Boolean);
procedure RequestKeyFrame;
function GetStats: TsgcRTP_Stats;
```

