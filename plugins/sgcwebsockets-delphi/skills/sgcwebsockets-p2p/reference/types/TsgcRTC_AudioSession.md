# TsgcRTC_AudioSession

kind: class
unit: sgcP2P_Audio_Session

## Properties

| Delphi | Type |
| --- | --- |
| `Encoder: TsgcAudioEncoderBase` | `TsgcAudioEncoderBase` |
| `Decoder: TsgcAudioDecoderBase` | `TsgcAudioDecoderBase` |
| `OwnsCodecs: Boolean` | `Boolean` |
| `CodecType: TsgcCodecType` | `TsgcCodecType` |
| `PayloadType: Byte` | `Byte` |
| `ClockRate: Integer (read-only)` | `Integer` |
| `SSRC: Cardinal (read-only)` | `Cardinal` |
| `RTPSession: TsgcRTP_Session (read-only)` | `TsgcRTP_Session` |
| `MTU: Integer` | `Integer` |
| `JitterDelay: Integer` | `Integer` |
| `SampleRate: Integer (read-only)` | `Integer` |
| `Channels: Integer (read-only)` | `Integer` |
| `Enabled: Boolean (read-only)` | `Boolean` |
| `Muted: Boolean` | `Boolean` |

## Events

| Delphi | Type |
| --- | --- |
| `OnDecodedAudio: TsgcAudioPCMEvent` | `TsgcAudioPCMEvent` |
| `OnPlaybackPCM: TsgcAudioPCMEvent` | `TsgcAudioPCMEvent` |
| `OnSendRTP: TsgcRTP_SendPacketEvent` | `TsgcRTP_SendPacketEvent` |
| `OnEncodedFrame: TsgcRTP_EncodedFrameEvent` | `TsgcRTP_EncodedFrameEvent` |
| `OnReceivedEncodedFrame: TsgcRTP_EncodedFrameEvent` | `TsgcRTP_EncodedFrameEvent` |

## Methods

```pascal
procedure Start;
procedure Stop;
procedure SendPCM(const aPCM: TBytes; aSamplesPerChannel: Integer);
procedure FeedCapturePCM(const aPCM: TBytes);
procedure SendEncodedFrame(const aData: TBytes; aSamplesPerChannel: Integer);
procedure ProcessIncomingRTP(const aBytes: TBytes);
procedure ProcessIncomingRTCP(const aBytes: TBytes);
procedure Tick;
function GetStats: TsgcRTP_Stats;
```

