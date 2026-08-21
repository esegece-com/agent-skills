# TsgcRTCPeerConnection

unit: sgcP2P
Edition: Enterprise

Add `sgcP2P` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `RTCOptions: TsgcRTCPeerConnection_Options` | [TsgcRTCPeerConnection_Options](../types/TsgcRTCPeerConnection_Options.md) | `__property TsgcRTCPeerConnection_Options * RTCOptions;` |
| `Version: String (read-only)` | `String` | `__property UnicodeString Version /* read-only */;` |
| `ConnectionState: TsgcRTCConnectionState (read-only)` | [TsgcRTCConnectionState](../types/TsgcRTCConnectionState.md) | `__property TsgcRTCConnectionState * ConnectionState /* read-only */;` |
| `IsDTLSClient: Boolean (read-only)` | `Boolean` | `__property bool IsDTLSClient /* read-only */;` |
| `LocalDescription: string (read-only)` | `string` | `__property UnicodeString LocalDescription /* read-only */;` |
| `RemoteDescription: string (read-only)` | `string` | `__property UnicodeString RemoteDescription /* read-only */;` |
| `SelectedLocalCandidate: string (read-only)` | `string` | `__property UnicodeString SelectedLocalCandidate /* read-only */;` |
| `SelectedRemoteCandidate: string (read-only)` | `string` | `__property UnicodeString SelectedRemoteCandidate /* read-only */;` |
| `Renegotiating: Boolean (read-only)` | `Boolean` | `__property bool Renegotiating /* read-only */;` |
| `NegotiationNeeded: Boolean (read-only)` | `Boolean` | `__property bool NegotiationNeeded /* read-only */;` |
| `Polite: Boolean` | `Boolean` | `__property bool Polite;` |
| `SignalingState: TsgcRTCSignalingState (read-only)` | [TsgcRTCSignalingState](../types/TsgcRTCSignalingState.md) | `__property TsgcRTCSignalingState * SignalingState /* read-only */;` |
| `TrickleICE: Boolean` | `Boolean` | `__property bool TrickleICE;` |
| `DataChannelCount: Integer (read-only)` | `Integer` | `__property int DataChannelCount /* read-only */;` |
| `DataChannels[aIndex[aIndex: Integer]: TsgcRTCDataChannel (read-only)` | [TsgcRTCDataChannel](../types/TsgcRTCDataChannel.md) | `__property TsgcRTCDataChannel * DataChannels[aIndex[aIndex: Integer] /* read-only */;` |
| `TrackCount: Integer (read-only)` | `Integer` | `__property int TrackCount /* read-only */;` |
| `Tracks[aIndex[aIndex: Integer]: TsgcRTCTrack (read-only)` | [TsgcRTCTrack](../types/TsgcRTCTrack.md) | `__property TsgcRTCTrack * Tracks[aIndex[aIndex: Integer] /* read-only */;` |
| `SelectedSRTPProfile: string (read-only)` | `string` | `__property UnicodeString SelectedSRTPProfile /* read-only */;` |

## Events

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `OnRTCWebSocketBeforeConnect: TsgcRTCWebSocketBeforeConnectEvent` | [TsgcRTCWebSocketBeforeConnectEvent](../types/TsgcRTCWebSocketBeforeConnectEvent.md) | `__property TsgcRTCWebSocketBeforeConnectEvent OnRTCWebSocketBeforeConnect;` |
| `OnRTCWebSocketConnect: TsgcRTCWebSocketConnectEvent` | [TsgcRTCWebSocketConnectEvent](../types/TsgcRTCWebSocketConnectEvent.md) | `__property TsgcRTCWebSocketConnectEvent OnRTCWebSocketConnect;` |
| `OnRTCWebSocketDisconnect: TsgcRTCWebSocketDisconnectEvent` | [TsgcRTCWebSocketDisconnectEvent](../types/TsgcRTCWebSocketDisconnectEvent.md) | `__property TsgcRTCWebSocketDisconnectEvent OnRTCWebSocketDisconnect;` |
| `OnRTCWebSocketRemoteDisconnect: TsgcRTCWebSocketRemoteDisconnectEvent` | [TsgcRTCWebSocketRemoteDisconnectEvent](../types/TsgcRTCWebSocketRemoteDisconnectEvent.md) | `__property TsgcRTCWebSocketRemoteDisconnectEvent OnRTCWebSocketRemoteDisconnect;` |
| `OnRTCWebSocketMessage: TsgcRTCWebSocketMessageEvent` | [TsgcRTCWebSocketMessageEvent](../types/TsgcRTCWebSocketMessageEvent.md) | `__property TsgcRTCWebSocketMessageEvent OnRTCWebSocketMessage;` |
| `OnRTCLocalCandidate: TsgcRTCLocalCandidateEvent` | [TsgcRTCLocalCandidateEvent](../types/TsgcRTCLocalCandidateEvent.md) | `__property TsgcRTCLocalCandidateEvent OnRTCLocalCandidate;` |
| `OnRTCLocalDescription: TsgcRTCLocalDescriptionEvent` | [TsgcRTCLocalDescriptionEvent](../types/TsgcRTCLocalDescriptionEvent.md) | `__property TsgcRTCLocalDescriptionEvent OnRTCLocalDescription;` |
| `OnRTCRemoteCandidate: TsgcRTCRemoteCandidateEvent` | [TsgcRTCRemoteCandidateEvent](../types/TsgcRTCRemoteCandidateEvent.md) | `__property TsgcRTCRemoteCandidateEvent OnRTCRemoteCandidate;` |
| `OnRTCRemoteDescription: TsgcRTCRemoteDescriptionEvent` | [TsgcRTCRemoteDescriptionEvent](../types/TsgcRTCRemoteDescriptionEvent.md) | `__property TsgcRTCRemoteDescriptionEvent OnRTCRemoteDescription;` |
| `OnRTCCandidatePairNominated: TsgcRTCCandidatePairNominatedEvent` | [TsgcRTCCandidatePairNominatedEvent](../types/TsgcRTCCandidatePairNominatedEvent.md) | `__property TsgcRTCCandidatePairNominatedEvent OnRTCCandidatePairNominated;` |
| `OnRTCCandidatePairFailed: TsgcRTCCandidatePairFailedEvent` | [TsgcRTCCandidatePairFailedEvent](../types/TsgcRTCCandidatePairFailedEvent.md) | `__property TsgcRTCCandidatePairFailedEvent OnRTCCandidatePairFailed;` |
| `OnRTCConnect: TsgcRTCConnectEvent` | [TsgcRTCConnectEvent](../types/TsgcRTCConnectEvent.md) | `__property TsgcRTCConnectEvent OnRTCConnect;` |
| `OnRTCMessage: TsgcRTCMessageEvent` | [TsgcRTCMessageEvent](../types/TsgcRTCMessageEvent.md) | `__property TsgcRTCMessageEvent OnRTCMessage;` |
| `OnRTCException: TsgcRTCExceptionEvent` | [TsgcRTCExceptionEvent](../types/TsgcRTCExceptionEvent.md) | `__property TsgcRTCExceptionEvent OnRTCException;` |
| `OnLocalDescription: TsgcRTCSDPEvent` | [TsgcRTCSDPEvent](../types/TsgcRTCSDPEvent.md) | `__property TsgcRTCSDPEvent OnLocalDescription;` |
| `OnIceCandidate: TsgcRTCIceCandidateEvent` | [TsgcRTCIceCandidateEvent](../types/TsgcRTCIceCandidateEvent.md) | `__property TsgcRTCIceCandidateEvent OnIceCandidate;` |
| `OnConnectionStateChange: TsgcRTCConnectionStateEvent` | [TsgcRTCConnectionStateEvent](../types/TsgcRTCConnectionStateEvent.md) | `__property TsgcRTCConnectionStateEvent OnConnectionStateChange;` |
| `OnNegotiationNeeded: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnNegotiationNeeded;` |
| `OnError: TsgcRTCErrorEvent` | [TsgcRTCErrorEvent](../types/TsgcRTCErrorEvent.md) | `__property TsgcRTCErrorEvent OnError;` |
| `OnDataChannel: TsgcRTCDataChannelEvent` | [TsgcRTCDataChannelEvent](../types/TsgcRTCDataChannelEvent.md) | `__property TsgcRTCDataChannelEvent OnDataChannel;` |
| `OnTrack: TsgcRTCTrackEvent` | [TsgcRTCTrackEvent](../types/TsgcRTCTrackEvent.md) | `__property TsgcRTCTrackEvent OnTrack;` |

## Methods

Delphi

```pascal
procedure Clear;
procedure GatherCandidates;
procedure WriteData(const aText: string);
procedure CreateOffer;
procedure CreateAnswer;
procedure SetLocalDescription(const aType: string; const aSDP: string = '');
procedure SetRemoteDescription(const aType: string; const aSDP: string = '');
procedure AddIceCandidate(const aCandidate, aSdpMid: string; aSdpMLineIndex: Integer);
procedure RestartIce;
procedure Close;
function CreateDataChannel(const aLabel: string; aOrdered: Boolean = True; aMaxRetransmits: Integer = -1; aMaxPacketLifeTime: Integer = -1; const aProtocol: string = ''): TsgcRTCDataChannel;
function AddTrack(aKind: TsgcRTCTrackKind; aCodec: TsgcCodecType; const aTrackId: string = ''): TsgcRTCTrack;
procedure RemoveTrack(aTrack: TsgcRTCTrack);
```

C++Builder

```cpp
void __fastcall Clear();
void __fastcall GatherCandidates();
void __fastcall WriteData(const UnicodeString aText);
void __fastcall CreateOffer();
void __fastcall CreateAnswer();
void __fastcall SetLocalDescription(const UnicodeString aType, const UnicodeString aSDP = '');
void __fastcall SetRemoteDescription(const UnicodeString aType, const UnicodeString aSDP = '');
void __fastcall AddIceCandidate(const UnicodeString aCandidate, const UnicodeString aSdpMid, int aSdpMLineIndex);
void __fastcall RestartIce();
void __fastcall Close();
TsgcRTCDataChannel * __fastcall CreateDataChannel(const UnicodeString aLabel, bool aOrdered = True, int aMaxRetransmits = -1, int aMaxPacketLifeTime = -1, const UnicodeString aProtocol = '');
TsgcRTCTrack * __fastcall AddTrack(TsgcRTCTrackKind * aKind, TsgcCodecType * aCodec, const UnicodeString aTrackId = '');
void __fastcall RemoveTrack(TsgcRTCTrack * aTrack);
```

