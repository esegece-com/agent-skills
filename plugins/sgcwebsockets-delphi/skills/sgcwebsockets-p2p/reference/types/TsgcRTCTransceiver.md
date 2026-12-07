# TsgcRTCTransceiver

kind: class
unit: sgcP2P_RTC_Media

## Properties

| Delphi | Type |
| --- | --- |
| `Mid: string` | `string` |
| `Kind: TsgcRTCTrackKind (read-only)` | `TsgcRTCTrackKind` |
| `Codec: TsgcCodecType (read-only)` | `TsgcCodecType` |
| `PayloadType: Byte` | `Byte` |
| `Direction: TsgcRTCTransceiverDirection` | `TsgcRTCTransceiverDirection` |
| `RemoteDirection: TsgcRTCTransceiverDirection` | `TsgcRTCTransceiverDirection` |
| `AudioSession: TsgcRTC_AudioSession (read-only)` | `TsgcRTC_AudioSession` |
| `VideoSession: TsgcRTC_VideoSession (read-only)` | `TsgcRTC_VideoSession` |
| `LocalTrack: TsgcRTCTrack (read-only)` | `TsgcRTCTrack` |
| `RemoteTrack: TsgcRTCTrack (read-only)` | `TsgcRTCTrack` |
| `LocalSSRC: Cardinal (read-only)` | `Cardinal` |
| `RemoteSSRC: Cardinal` | `Cardinal` |
| `RemoteTrackNotified: Boolean` | `Boolean` |
| `Rejected: Boolean` | `Boolean` |
| `Stopped: Boolean` | `Boolean` |
| `MidExtensionId: Byte (read-only)` | `Byte` |
| `AbsSendTimeExtensionId: Byte` | `Byte` |
| `TransportCCExtensionId: Byte` | `Byte` |
| `RemoteFmtp: string` | `string` |
| `RemoteFeedback: string` | `string` |
| `RTPSession: TsgcRTP_Session (read-only)` | `TsgcRTP_Session` |
| `RTXPayloadType: Byte (read-only)` | `Byte` |
| `RTXSSRC: Cardinal (read-only)` | `Cardinal` |
| `RemoteRTXSSRC: Cardinal` | `Cardinal` |
| `FECPayloadType: Byte (read-only)` | `Byte` |
| `REDPayloadType: Byte (read-only)` | `Byte` |

## Events

| Delphi | Type |
| --- | --- |
| `OnSendRTP: TsgcRTCTransceiverSendEvent` | `TsgcRTCTransceiverSendEvent` |

## Methods

```pascal
function CreateLocalTrack(const aTrackId, aStreamId: string): TsgcRTCTrack;
function CreateRemoteTrack(aSSRC: Cardinal; const aTrackId, aStreamId: string): TsgcRTCTrack;
procedure ProcessRTP(const aBytes: TBytes);
procedure ProcessRTCP(const aBytes: TBytes);
procedure Tick;
procedure Stop;
function GetStats: TsgcRTP_Stats;
procedure AddPayloadType(aPayloadType: Byte);
procedure SetMIDExtension(aExtId: Byte);
procedure SetTransportSeqCounter(aCounter: TsgcRTP_TransportSeqCounter);
procedure EnableCongestionControl(aEnabled: Boolean; aPacing: Boolean = False);
procedure EnableREMB(aEnabled: Boolean; aAbsSendTimeId: Byte);
function EnableRTX(aRTXPayloadType: Byte): Cardinal;
procedure DisableRTX;
procedure EnableFEC(aFECPayloadType, aREDPayloadType: Byte; aProtectionFactor: Integer);
procedure DisableFEC;
procedure StopSending;
procedure EndRemoteTrack;
```

