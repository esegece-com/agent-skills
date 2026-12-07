# TsgcRTCTransceiver

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

## Properties

| Property | Type |
| --- | --- |
| `byte AbsSendTimeExtensionId { get; set; }` | `byte` |
| `TsgcRTC_AudioSession AudioSession { get; }` | [TsgcRTC_AudioSession](TsgcRTC_AudioSession.md) |
| `TsgcCodecType Codec { get; }` | [TsgcCodecType](TsgcCodecType.md) |
| `TsgcRTCTransceiverDirection Direction { get; set; }` | `TsgcRTCTransceiverDirection` |
| `byte FECPayloadType { get; }` | `byte` |
| `TsgcRTCTrackKind Kind { get; }` | [TsgcRTCTrackKind](TsgcRTCTrackKind.md) |
| `long LocalSSRC { get; }` | `long` |
| `TsgcRTCTrack LocalTrack { get; }` | [TsgcRTCTrack](TsgcRTCTrack.md) |
| `string Mid { get; set; }` | `string` |
| `byte MidExtensionId { get; }` | `byte` |
| `byte PayloadType { get; set; }` | `byte` |
| `byte REDPayloadType { get; }` | `byte` |
| `TsgcRTP_Session RTPSession { get; }` | `TsgcRTP_Session` |
| `byte RTXPayloadType { get; }` | `byte` |
| `long RTXSSRC { get; }` | `long` |
| `bool Rejected { get; set; }` | `bool` |
| `TsgcRTCTransceiverDirection RemoteDirection { get; set; }` | `TsgcRTCTransceiverDirection` |
| `string RemoteFeedback { get; set; }` | `string` |
| `string RemoteFmtp { get; set; }` | `string` |
| `long RemoteRTXSSRC { get; set; }` | `long` |
| `long RemoteSSRC { get; set; }` | `long` |
| `TsgcRTCTrack RemoteTrack { get; }` | [TsgcRTCTrack](TsgcRTCTrack.md) |
| `bool RemoteTrackNotified { get; set; }` | `bool` |
| `bool Stopped { get; set; }` | `bool` |
| `byte TransportCCExtensionId { get; set; }` | `byte` |
| `TsgcRTC_VideoSession VideoSession { get; }` | [TsgcRTC_VideoSession](TsgcRTC_VideoSession.md) |

## Events

| Event | Handler |
| --- | --- |
| `OnSendRTP` | `TsgcRTCTransceiverSendEvent` |

## Methods

| Method | Returns |
| --- | --- |
| `void AddPayloadType(byte aPayloadType)` | `void` |
| `TsgcRTCTrack CreateLocalTrack(string aTrackId, string aStreamId)` | [TsgcRTCTrack](TsgcRTCTrack.md) |
| `TsgcRTCTrack CreateRemoteTrack(long aSSRC, string aTrackId, string aStreamId)` | [TsgcRTCTrack](TsgcRTCTrack.md) |
| `void DisableFEC()` | `void` |
| `void DisableRTX()` | `void` |
| `void Dispose()` | `void` |
| `void EnableCongestionControl(bool aEnabled, bool aPacing)` | `void` |
| `void EnableFEC(byte aFECPayloadType, byte aREDPayloadType, int aProtectionFactor)` | `void` |
| `void EnableREMB(bool aEnabled, byte aAbsSendTimeId)` | `void` |
| `long EnableRTX(byte aRTXPayloadType)` | `long` |
| `void EndRemoteTrack()` | `void` |
| `TsgcRTP_Stats GetStats()` | [TsgcRTP_Stats](TsgcRTP_Stats.md) |
| `void ProcessRTCP(byte[] aBytes)` | `void` |
| `void ProcessRTP(byte[] aBytes)` | `void` |
| `void SetMIDExtension(byte aExtId)` | `void` |
| `void SetTransportSeqCounter(TsgcRTP_TransportSeqCounter aCounter)` | `void` |
| `void Stop()` | `void` |
| `void StopSending()` | `void` |
| `void Tick()` | `void` |

