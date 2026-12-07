# TsgcRTCPeerConnection

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets
delphi unit: sgcP2P

Add `using esegece.sgcWebSockets;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `TsgcRTCConnectionState ConnectionState { get; }` | [TsgcRTCConnectionState](../types/TsgcRTCConnectionState.md) |
| `int DataChannelCount { get; }` | `int` |
| `bool IsDTLSClient { get; }` | `bool` |
| `string LastError { get; }` | `string` |
| `string LocalDescription { get; }` | `string` |
| `bool NegotiationNeeded { get; }` | `bool` |
| `TwsNotifyEvent NotifyEvents { get; set; }` | [TwsNotifyEvent](../types/TwsNotifyEvent.md) |
| `bool Polite { get; set; }` | `bool` |
| `bool QueueMessages { get; set; }` | `bool` |
| `TsgcRTCPeerConnection_Options RTCOptions { get; set; }` | [TsgcRTCPeerConnection_Options](../types/TsgcRTCPeerConnection_Options.md) |
| `string RemoteDescription { get; }` | `string` |
| `bool Renegotiating { get; }` | `bool` |
| `string SelectedLocalCandidate { get; }` | `string` |
| `string SelectedRemoteCandidate { get; }` | `string` |
| `string SelectedSRTPProfile { get; }` | `string` |
| `TsgcRTCSignalingState SignalingState { get; }` | [TsgcRTCSignalingState](../types/TsgcRTCSignalingState.md) |
| `int TrackCount { get; }` | `int` |
| `bool TrickleICE { get; set; }` | `bool` |
| `string Version { get; }` | `string` |

## Events

| Event | Handler |
| --- | --- |
| `OnBinary` | [TsgcWSBinaryEvent](../types/TsgcWSBinaryEvent.md) |
| `OnConnect` | [TsgcWSConnectEvent](../types/TsgcWSConnectEvent.md) |
| `OnConnectionStateChange` | [TsgcRTCConnectionStateEvent](../types/TsgcRTCConnectionStateEvent.md) |
| `OnDataChannel` | [TsgcRTCDataChannelEvent](../types/TsgcRTCDataChannelEvent.md) |
| `OnDisconnect` | [TsgcWSDisconnectEvent](../types/TsgcWSDisconnectEvent.md) |
| `OnError` | [TsgcRTCErrorEvent](../types/TsgcRTCErrorEvent.md) |
| `OnException` | [TsgcExceptionEvent](../types/TsgcExceptionEvent.md) |
| `OnFragmented` | [TsgcWSFragmentedEvent](../types/TsgcWSFragmentedEvent.md) |
| `OnIceCandidate` | [TsgcRTCIceCandidateEvent](../types/TsgcRTCIceCandidateEvent.md) |
| `OnLocalDescription` | [TsgcRTCSDPEvent](../types/TsgcRTCSDPEvent.md) |
| `OnMessage` | [TsgcWSMessageEvent](../types/TsgcWSMessageEvent.md) |
| `OnNegotiationNeeded` | `EventHandler` |
| `OnQueueDrained` | [TsgcWSQueueDrainedEvent](../types/TsgcWSQueueDrainedEvent.md) |
| `OnRTCCandidatePairFailed` | [TsgcRTCCandidatePairFailedEvent](../types/TsgcRTCCandidatePairFailedEvent.md) |
| `OnRTCCandidatePairNominated` | [TsgcRTCCandidatePairNominatedEvent](../types/TsgcRTCCandidatePairNominatedEvent.md) |
| `OnRTCConnect` | [TsgcRTCConnectEvent](../types/TsgcRTCConnectEvent.md) |
| `OnRTCException` | [TsgcRTCExceptionEvent](../types/TsgcRTCExceptionEvent.md) |
| `OnRTCLocalCandidate` | [TsgcRTCLocalCandidateEvent](../types/TsgcRTCLocalCandidateEvent.md) |
| `OnRTCLocalDescription` | [TsgcRTCLocalDescriptionEvent](../types/TsgcRTCLocalDescriptionEvent.md) |
| `OnRTCMessage` | [TsgcRTCMessageEvent](../types/TsgcRTCMessageEvent.md) |
| `OnRTCRemoteCandidate` | [TsgcRTCRemoteCandidateEvent](../types/TsgcRTCRemoteCandidateEvent.md) |
| `OnRTCRemoteDescription` | [TsgcRTCRemoteDescriptionEvent](../types/TsgcRTCRemoteDescriptionEvent.md) |
| `OnRTCWebSocketBeforeConnect` | [TsgcRTCWebSocketBeforeConnectEvent](../types/TsgcRTCWebSocketBeforeConnectEvent.md) |
| `OnRTCWebSocketConnect` | [TsgcRTCWebSocketConnectEvent](../types/TsgcRTCWebSocketConnectEvent.md) |
| `OnRTCWebSocketDisconnect` | [TsgcRTCWebSocketDisconnectEvent](../types/TsgcRTCWebSocketDisconnectEvent.md) |
| `OnRTCWebSocketMessage` | [TsgcRTCWebSocketMessageEvent](../types/TsgcRTCWebSocketMessageEvent.md) |
| `OnRTCWebSocketRemoteDisconnect` | [TsgcRTCWebSocketRemoteDisconnectEvent](../types/TsgcRTCWebSocketRemoteDisconnectEvent.md) |
| `OnSendBufferFull` | [TsgcWSSendBufferFullEvent](../types/TsgcWSSendBufferFullEvent.md) |
| `OnTrack` | [TsgcRTCTrackEvent](../types/TsgcRTCTrackEvent.md) |

## Methods

| Method | Returns |
| --- | --- |
| `void AddIceCandidate(string aCandidate, string aSdpMid, int aSdpMLineIndex)` | `void` |
| `TsgcRTCTrack AddTrack(TsgcRTCTrackKind aKind, TsgcCodecType aCodec, string aTrackId)` | [TsgcRTCTrack](../types/TsgcRTCTrack.md) |
| `void Clear()` | `void` |
| `void Close()` | `void` |
| `void CreateAnswer()` | `void` |
| `TsgcRTCDataChannel CreateDataChannel(string aLabel, bool aOrdered, int aMaxRetransmits, int aMaxPacketLifeTime, string aProtocol)` | [TsgcRTCDataChannel](../types/TsgcRTCDataChannel.md) |
| `void CreateOffer()` | `void` |
| `TsgcRTCDataChannel DataChannels(int aIndex)` | [TsgcRTCDataChannel](../types/TsgcRTCDataChannel.md) |
| `void Dispose()` | `void` |
| `void GatherCandidates()` | `void` |
| `void QueueClear()` | `void` |
| `void RemoveTrack(TsgcRTCTrack aTrack)` | `void` |
| `void RestartIce()` | `void` |
| `void SetLocalDescription(string aType, string aSDP)` | `void` |
| `void SetNotifyEvents(TwsNotifyEvent Value)` | `void` |
| `void SetRemoteDescription(string aType, string aSDP)` | `void` |
| `TsgcRTCTrack Tracks(int aIndex)` | [TsgcRTCTrack](../types/TsgcRTCTrack.md) |
| `void WriteData(string aText)` | `void` |
| `void WriteData(byte[] aBytes)` | `void` |

