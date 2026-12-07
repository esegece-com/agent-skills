# TsgcRTCPeerConnection

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets
delphi unit: sgcP2P

Add `using esegece.sgcWebSockets;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Overview

The TsgcRTCPeerConnection is a client component that allows you to connect peers using P2P through UDP.

**[*Currently this component is in development]**

The TsgcRTCPeerConnection is a client component that allows you to connect peers using P2P through UDP. The flow can be broken into 4 steps:

- Signaling
- Connecting
- Securing
- Communicating

To implement those steps, the client makes use of the following protocols:

- **WebSocket:** this protocol is used for signaling, the clients exchange the Session Description Protocol and the local, public and Relayed IP addresses.
- **UDP:** this is the transport protocol, the client uses UDP to send/receive messages between peers.
- **DTLS:** similar to TLS, is an encryption specification that secures the message between peers, avoiding third-parties to read/write messages.
- **STUN:** protocol to obtain the public IP address.
- **TURN:** protocol to relay IP addresses when peers are behind NATs.
- **ICE:** protocol to find which IP Address and Ports are accessible between peers.

### Signaling

When the client starts it has no idea who it is going to communicate with or what it is going to communicate about. Signaling uses the SDP (Session Description Protocol) which contains details like:

- IPs and Ports where the peer is reachable.
- Fingerprint's Certificate used to secure the communication.
- User and Password.
- ...

The Signaling makes use of the WebSocket protocol to exchange the data, it works through a subprotocol and it's implemented in the TsgcWSPServer_RTCPeerConnection component on server side.

The TsgcRTCPeerConnection already creates internally a websocket client with TsgcWSPClient_RTCPeerConnection attached.

To obtain the IPs and Ports, the client makes use of the STUN/TURN protocols to obtain this information. So a STUN/TURN server is required too.

**Links:**

- RTCPeerConnection WebSocket Server
- RTCPeerConnection WebSocket Client
- RTCPeerConnection STUN TURN
- RTCPeerConnection Signaling

### Connecting

Once the 2 peers know the candidates and SDPs, the client uses another standard protocol called ICE.

ICE (Interactive Connection Establishment) allows the establishment of a connection between 2 peers. The peers can be in the same network or behind a NAT... ICE is a solution to establishing a direct connection without a central server. If the connection cannot be P2P, ICE will use TURN to relay the data using a TURN server.

Once ICE finds a valid candidate that can connect between the two peers, the next step is to encrypt the communication.

**Links:**

- RTCPeerConnection ICE

### Securing

After the peers have connected, the communication must be secure. This is done using DTLS, which is a cryptographic protocol used to secure communication over UDP.

Once the DTLS handshake has been successfully processed, another protocol is used, SRTP (Secure Real-Time Transport Protocol), currently SRTP is not implemented.

**Links:**

- RTCPeerConnection DTLS

### Communicating

Once the 2 peers are using a secure protocol, the communication is done using 2 protocols:

- **RTP:** Real Time Transport Protocol: used to exchange media encrypted with SRTP.
- **SCTP:** Stream Control Transmission Protocol, used to send and receive DataChannel messages encrypted with dTLS.

Currently these protocols are not implemented, but you can send/receive data using DTLS over UDP.

**Links:**

- RTCPeerConnection Data

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `TsgcRTCConnectionState ConnectionState { get; }` | [TsgcRTCConnectionState](../types/TsgcRTCConnectionState.md) | |
| `int DataChannelCount { get; }` | `int` | |
| `bool IsDTLSClient { get; }` | `bool` | |
| `string LastError { get; }` | `string` | |
| `string LocalDescription { get; }` | `string` | |
| `bool NegotiationNeeded { get; }` | `bool` | |
| `TwsNotifyEvent NotifyEvents { get; set; }` | [TwsNotifyEvent](../types/TwsNotifyEvent.md) | |
| `bool Polite { get; set; }` | `bool` | |
| `bool QueueMessages { get; set; }` | `bool` | |
| `TsgcRTCPeerConnection_Options RTCOptions { get; set; }` | [TsgcRTCPeerConnection_Options](../types/TsgcRTCPeerConnection_Options.md) | Connection options: STUN/TURN server, ICE transport policy, signalling WebSocket endpoint and DTLS encryption settings. |
| `string RemoteDescription { get; }` | `string` | |
| `bool Renegotiating { get; }` | `bool` | |
| `string SelectedLocalCandidate { get; }` | `string` | |
| `string SelectedRemoteCandidate { get; }` | `string` | |
| `string SelectedSRTPProfile { get; }` | `string` | |
| `TsgcRTCSignalingState SignalingState { get; }` | [TsgcRTCSignalingState](../types/TsgcRTCSignalingState.md) | |
| `int TrackCount { get; }` | `int` | |
| `bool TrickleICE { get; set; }` | `bool` | |
| `string Version { get; }` | `string` | Read-only component version string. |

## Events

| Event | Handler | Description |
| --- | --- | --- |
| `OnBinary` | [TsgcWSBinaryEvent](../types/TsgcWSBinaryEvent.md) | |
| `OnConnect` | [TsgcWSConnectEvent](../types/TsgcWSConnectEvent.md) | |
| `OnConnectionStateChange` | [TsgcRTCConnectionStateEvent](../types/TsgcRTCConnectionStateEvent.md) | |
| `OnDataChannel` | [TsgcRTCDataChannelEvent](../types/TsgcRTCDataChannelEvent.md) | |
| `OnDisconnect` | [TsgcWSDisconnectEvent](../types/TsgcWSDisconnectEvent.md) | |
| `OnError` | [TsgcRTCErrorEvent](../types/TsgcRTCErrorEvent.md) | |
| `OnException` | [TsgcExceptionEvent](../types/TsgcExceptionEvent.md) | |
| `OnFragmented` | [TsgcWSFragmentedEvent](../types/TsgcWSFragmentedEvent.md) | |
| `OnIceCandidate` | [TsgcRTCIceCandidateEvent](../types/TsgcRTCIceCandidateEvent.md) | |
| `OnLocalDescription` | [TsgcRTCSDPEvent](../types/TsgcRTCSDPEvent.md) | |
| `OnMessage` | [TsgcWSMessageEvent](../types/TsgcWSMessageEvent.md) | |
| `OnNegotiationNeeded` | `EventHandler` | |
| `OnQueueDrained` | [TsgcWSQueueDrainedEvent](../types/TsgcWSQueueDrainedEvent.md) | |
| `OnRTCCandidatePairFailed` | [TsgcRTCCandidatePairFailedEvent](../types/TsgcRTCCandidatePairFailedEvent.md) | Fired when an ICE candidate pair fails the connectivity check; the reason is provided. |
| `OnRTCCandidatePairNominated` | [TsgcRTCCandidatePairNominatedEvent](../types/TsgcRTCCandidatePairNominatedEvent.md) | Fired when ICE connectivity checks nominate a candidate pair; set Accept to False to reject. |
| `OnRTCConnect` | [TsgcRTCConnectEvent](../types/TsgcRTCConnectEvent.md) | Fired when the data channel is open and ready to send and receive data. |
| `OnRTCException` | [TsgcRTCExceptionEvent](../types/TsgcRTCExceptionEvent.md) | Fired when an exception is raised inside the peer-connection pipeline. |
| `OnRTCLocalCandidate` | [TsgcRTCLocalCandidateEvent](../types/TsgcRTCLocalCandidateEvent.md) | Fired when a local ICE candidate has been gathered; set Accept to False to drop it. |
| `OnRTCLocalDescription` | [TsgcRTCLocalDescriptionEvent](../types/TsgcRTCLocalDescriptionEvent.md) | Fired when the local SDP offer/answer has been generated and can be edited. |
| `OnRTCMessage` | [TsgcRTCMessageEvent](../types/TsgcRTCMessageEvent.md) | Fired when data is received from the remote peer through the data channel. |
| `OnRTCRemoteCandidate` | [TsgcRTCRemoteCandidateEvent](../types/TsgcRTCRemoteCandidateEvent.md) | Fired when a remote ICE candidate is received; set Accept to False to drop it. |
| `OnRTCRemoteDescription` | [TsgcRTCRemoteDescriptionEvent](../types/TsgcRTCRemoteDescriptionEvent.md) | Fired when the remote SDP offer/answer is received through signalling. |
| `OnRTCWebSocketBeforeConnect` | [TsgcRTCWebSocketBeforeConnectEvent](../types/TsgcRTCWebSocketBeforeConnectEvent.md) | Fired before the signalling WebSocket client connects; lets you tweak the client. |
| `OnRTCWebSocketConnect` | [TsgcRTCWebSocketConnectEvent](../types/TsgcRTCWebSocketConnectEvent.md) | Fired when the signalling WebSocket has connected to the server. |
| `OnRTCWebSocketDisconnect` | [TsgcRTCWebSocketDisconnectEvent](../types/TsgcRTCWebSocketDisconnectEvent.md) | Fired when the signalling WebSocket disconnects; the close code is provided. |
| `OnRTCWebSocketMessage` | [TsgcRTCWebSocketMessageEvent](../types/TsgcRTCWebSocketMessageEvent.md) | Fired when a raw signalling text message is received on the WebSocket. |
| `OnRTCWebSocketRemoteDisconnect` | [TsgcRTCWebSocketRemoteDisconnectEvent](../types/TsgcRTCWebSocketRemoteDisconnectEvent.md) | Fired when the remote peer requests a disconnect via signalling. |
| `OnSendBufferFull` | [TsgcWSSendBufferFullEvent](../types/TsgcWSSendBufferFullEvent.md) | |
| `OnTrack` | [TsgcRTCTrackEvent](../types/TsgcRTCTrackEvent.md) | |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `void AddIceCandidate(string aCandidate, string aSdpMid, int aSdpMLineIndex)` | `void` | |
| `TsgcRTCTrack AddTrack(TsgcRTCTrackKind aKind, TsgcCodecType aCodec, string aTrackId)` | [TsgcRTCTrack](../types/TsgcRTCTrack.md) | |
| `void Clear()` | `void` | Resets the peer-connection state and releases the active channel binding. |
| `void Close()` | `void` | |
| `void CreateAnswer()` | `void` | |
| `TsgcRTCDataChannel CreateDataChannel(string aLabel, bool aOrdered, int aMaxRetransmits, int aMaxPacketLifeTime, string aProtocol)` | [TsgcRTCDataChannel](../types/TsgcRTCDataChannel.md) | |
| `void CreateOffer()` | `void` | |
| `TsgcRTCDataChannel DataChannels(int aIndex)` | [TsgcRTCDataChannel](../types/TsgcRTCDataChannel.md) | |
| `void Dispose()` | `void` | |
| `void GatherCandidates()` | `void` | Starts the ICE candidate gathering process. |
| `void QueueClear()` | `void` | |
| `void RemoveTrack(TsgcRTCTrack aTrack)` | `void` | |
| `void RestartIce()` | `void` | |
| `void SetLocalDescription(string aType, string aSDP)` | `void` | |
| `void SetNotifyEvents(TwsNotifyEvent Value)` | `void` | |
| `void SetRemoteDescription(string aType, string aSDP)` | `void` | |
| `TsgcRTCTrack Tracks(int aIndex)` | [TsgcRTCTrack](../types/TsgcRTCTrack.md) | |
| `void WriteData(string aText)` | `void` | Sends data to the remote peer through the negotiated candidate pair. |
| `void WriteData(byte[] aBytes)` | `void` | Sends data to the remote peer through the negotiated candidate pair. |

## Method details

### Clear

Resets the peer-connection state and releases the active channel binding.

```csharp
void Clear();
```

**Remarks**

Discards the currently nominated candidate pair, the DTLS candidate pair and any TURN channel binding that had been created for the session. Call it before restarting a negotiation, switching rooms, or when the remote peer has disconnected and you want to reuse the same component instance for a new session.

Clear does not close the signalling WebSocket nor release the options; set Active to False on the WebSocket or free the component to tear down the underlying connections.

### GatherCandidates

Starts the ICE candidate gathering process.

```csharp
void GatherCandidates();
```

**Remarks**

Entry point of the full WebRTC session. The method:

- Connects the internal signalling WebSocket client to the server configured in RTCOptions.WebSocket (firing OnRTCWebSocketBeforeConnect and OnRTCWebSocketConnect).
- Starts the ICE agent, which uses the configured STUN/TURN server to produce host, server-reflexive and relayed candidates. Each candidate is reported through OnRTCLocalCandidate and forwarded to the peer over the signalling channel.
- Triggers SDP negotiation; the local description is raised through OnRTCLocalDescription.

If the signalling WebSocket cannot be reached the method raises an exception; otherwise the handshake runs asynchronously until a candidate pair is nominated and OnRTCConnect is fired.

### WriteData

Sends data to the remote peer through the negotiated candidate pair.

```csharp
void WriteData(string aText);
void WriteData(byte[] aBytes);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aText` | `string` | UTF-8 payload to transmit to the remote peer. |

**Remarks**

Routes the supplied payload through the candidate pair that was nominated by ICE. The transport chosen depends on the remote candidate type:

- **Host / Peer-Reflexive / Server-Reflexive** — the bytes are sent directly to the remote IP and port; if DTLS is enabled in RTCOptions.DTLS the payload is encrypted first.
- **Relay** — the bytes are relayed through the TURN server, using the existing channel binding (SendChannelData) when available or an indication otherwise.

Call WriteData only after OnRTCConnect has fired; writing before a candidate pair is nominated is silently ignored.

