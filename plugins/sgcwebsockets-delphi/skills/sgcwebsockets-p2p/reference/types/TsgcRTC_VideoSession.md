# TsgcRTC_VideoSession

kind: class
unit: sgcP2P_Video_Session

## Properties

| Delphi | Type |
| --- | --- |
| `Encoder: TsgcVideoEncoderBase` | `TsgcVideoEncoderBase` |
| `Decoder: TsgcVideoDecoderBase` | `TsgcVideoDecoderBase` |
| `OwnsCodecs: Boolean` | `Boolean` |
| `CodecType: TsgcCodecType` | `TsgcCodecType` |
| `PayloadType: Byte` | `Byte` |
| `ClockRate: Integer (read-only)` | `Integer` |
| `SSRC: Cardinal (read-only)` | `Cardinal` |
| `RTPSession: TsgcRTP_Session (read-only)` | `TsgcRTP_Session` |
| `MTU: Integer` | `Integer` |
| `JitterDelay: Integer` | `Integer` |
| `Width: Integer` | `Integer` |
| `Height: Integer` | `Integer` |
| `FrameRate: Integer` | `Integer` |
| `Bitrate: Integer` | `Integer` |
| `Enabled: Boolean (read-only)` | `Boolean` |
| `AutoKeyFrameRequest: Boolean` | `Boolean` |

## Events

| Delphi | Type |
| --- | --- |
| `OnDecodedFrame: TsgcVideoFrameEvent` | `TsgcVideoFrameEvent` |
| `OnSendRTP: TsgcRTP_SendPacketEvent` | `TsgcRTP_SendPacketEvent` |
| `OnKeyFrameRequest: TsgcRTP_KeyFrameRequestEvent` | `TsgcRTP_KeyFrameRequestEvent` |
| `OnEncodedFrame: TsgcRTP_EncodedFrameEvent` | `TsgcRTP_EncodedFrameEvent` |
| `OnReceivedEncodedFrame: TsgcRTP_EncodedFrameEvent` | `TsgcRTP_EncodedFrameEvent` |

## Methods

```pascal
procedure Start;
procedure Stop;
procedure SendVideoFrame(const aFrame: TsgcVideoFrame; aForceKeyFrame: Boolean = False);
procedure SendEncodedFrame(const aData: TBytes; aIsKeyFrame: Boolean);
procedure ProcessIncomingRTP(const aBytes: TBytes);
procedure ProcessIncomingRTCP(const aBytes: TBytes);
procedure RequestKeyFrame;
procedure Tick;
function GetStats: TsgcRTP_Stats;
```

