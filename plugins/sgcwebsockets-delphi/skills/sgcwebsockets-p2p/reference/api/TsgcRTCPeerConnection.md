# TsgcRTCPeerConnection

unit: sgcP2P
Edition: Enterprise

Add `sgcP2P` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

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

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `RTCOptions: TsgcRTCPeerConnection_Options` | [TsgcRTCPeerConnection_Options](../types/TsgcRTCPeerConnection_Options.md) | `__property TsgcRTCPeerConnection_Options * RTCOptions;` | Connection options: STUN/TURN server, ICE transport policy, signalling WebSocket endpoint and DTLS encryption settings. |
| `Version: String (read-only)` | `String` | `__property UnicodeString Version /* read-only */;` | Read-only component version string. |
| `ConnectionState: TsgcRTCConnectionState (read-only)` | [TsgcRTCConnectionState](../types/TsgcRTCConnectionState.md) | `__property TsgcRTCConnectionState ConnectionState /* read-only */;` |  |
| `IsDTLSClient: Boolean (read-only)` | `Boolean` | `__property bool IsDTLSClient /* read-only */;` |  |
| `LocalDescription: string (read-only)` | `string` | `__property UnicodeString LocalDescription /* read-only */;` |  |
| `RemoteDescription: string (read-only)` | `string` | `__property UnicodeString RemoteDescription /* read-only */;` |  |
| `SelectedLocalCandidate: string (read-only)` | `string` | `__property UnicodeString SelectedLocalCandidate /* read-only */;` |  |
| `SelectedRemoteCandidate: string (read-only)` | `string` | `__property UnicodeString SelectedRemoteCandidate /* read-only */;` |  |
| `Renegotiating: Boolean (read-only)` | `Boolean` | `__property bool Renegotiating /* read-only */;` |  |
| `NegotiationNeeded: Boolean (read-only)` | `Boolean` | `__property bool NegotiationNeeded /* read-only */;` |  |
| `Polite: Boolean` | `Boolean` | `__property bool Polite;` |  |
| `SignalingState: TsgcRTCSignalingState (read-only)` | [TsgcRTCSignalingState](../types/TsgcRTCSignalingState.md) | `__property TsgcRTCSignalingState SignalingState /* read-only */;` |  |
| `TrickleICE: Boolean` | `Boolean` | `__property bool TrickleICE;` |  |
| `DataChannelCount: Integer (read-only)` | `Integer` | `__property int DataChannelCount /* read-only */;` |  |
| `DataChannels[aIndex: Integer]: TsgcRTCDataChannel (read-only)` | [TsgcRTCDataChannel](../types/TsgcRTCDataChannel.md) | `__property TsgcRTCDataChannel * DataChannels[aIndex: Integer] /* read-only */;` |  |
| `TrackCount: Integer (read-only)` | `Integer` | `__property int TrackCount /* read-only */;` |  |
| `Tracks[aIndex: Integer]: TsgcRTCTrack (read-only)` | [TsgcRTCTrack](../types/TsgcRTCTrack.md) | `__property TsgcRTCTrack * Tracks[aIndex: Integer] /* read-only */;` |  |
| `SelectedSRTPProfile: string (read-only)` | `string` | `__property UnicodeString SelectedSRTPProfile /* read-only */;` |  |

## Events

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `OnRTCWebSocketBeforeConnect: TsgcRTCWebSocketBeforeConnectEvent` | [TsgcRTCWebSocketBeforeConnectEvent](../types/TsgcRTCWebSocketBeforeConnectEvent.md) | `__property TsgcRTCWebSocketBeforeConnectEvent OnRTCWebSocketBeforeConnect;` | Fired before the signalling WebSocket client connects; lets you tweak the client. |
| `OnRTCWebSocketConnect: TsgcRTCWebSocketConnectEvent` | [TsgcRTCWebSocketConnectEvent](../types/TsgcRTCWebSocketConnectEvent.md) | `__property TsgcRTCWebSocketConnectEvent OnRTCWebSocketConnect;` | Fired when the signalling WebSocket has connected to the server. |
| `OnRTCWebSocketDisconnect: TsgcRTCWebSocketDisconnectEvent` | [TsgcRTCWebSocketDisconnectEvent](../types/TsgcRTCWebSocketDisconnectEvent.md) | `__property TsgcRTCWebSocketDisconnectEvent OnRTCWebSocketDisconnect;` | Fired when the signalling WebSocket disconnects; the close code is provided. |
| `OnRTCWebSocketRemoteDisconnect: TsgcRTCWebSocketRemoteDisconnectEvent` | [TsgcRTCWebSocketRemoteDisconnectEvent](../types/TsgcRTCWebSocketRemoteDisconnectEvent.md) | `__property TsgcRTCWebSocketRemoteDisconnectEvent OnRTCWebSocketRemoteDisconnect;` | Fired when the remote peer requests a disconnect via signalling. |
| `OnRTCWebSocketMessage: TsgcRTCWebSocketMessageEvent` | [TsgcRTCWebSocketMessageEvent](../types/TsgcRTCWebSocketMessageEvent.md) | `__property TsgcRTCWebSocketMessageEvent OnRTCWebSocketMessage;` | Fired when a raw signalling text message is received on the WebSocket. |
| `OnRTCLocalCandidate: TsgcRTCLocalCandidateEvent` | [TsgcRTCLocalCandidateEvent](../types/TsgcRTCLocalCandidateEvent.md) | `__property TsgcRTCLocalCandidateEvent OnRTCLocalCandidate;` | Fired when a local ICE candidate has been gathered; set Accept to False to drop it. |
| `OnRTCLocalDescription: TsgcRTCLocalDescriptionEvent` | [TsgcRTCLocalDescriptionEvent](../types/TsgcRTCLocalDescriptionEvent.md) | `__property TsgcRTCLocalDescriptionEvent OnRTCLocalDescription;` | Fired when the local SDP offer/answer has been generated and can be edited. |
| `OnRTCRemoteCandidate: TsgcRTCRemoteCandidateEvent` | [TsgcRTCRemoteCandidateEvent](../types/TsgcRTCRemoteCandidateEvent.md) | `__property TsgcRTCRemoteCandidateEvent OnRTCRemoteCandidate;` | Fired when a remote ICE candidate is received; set Accept to False to drop it. |
| `OnRTCRemoteDescription: TsgcRTCRemoteDescriptionEvent` | [TsgcRTCRemoteDescriptionEvent](../types/TsgcRTCRemoteDescriptionEvent.md) | `__property TsgcRTCRemoteDescriptionEvent OnRTCRemoteDescription;` | Fired when the remote SDP offer/answer is received through signalling. |
| `OnRTCCandidatePairNominated: TsgcRTCCandidatePairNominatedEvent` | [TsgcRTCCandidatePairNominatedEvent](../types/TsgcRTCCandidatePairNominatedEvent.md) | `__property TsgcRTCCandidatePairNominatedEvent OnRTCCandidatePairNominated;` | Fired when ICE connectivity checks nominate a candidate pair; set Accept to False to reject. |
| `OnRTCCandidatePairFailed: TsgcRTCCandidatePairFailedEvent` | [TsgcRTCCandidatePairFailedEvent](../types/TsgcRTCCandidatePairFailedEvent.md) | `__property TsgcRTCCandidatePairFailedEvent OnRTCCandidatePairFailed;` | Fired when an ICE candidate pair fails the connectivity check; the reason is provided. |
| `OnRTCConnect: TsgcRTCConnectEvent` | [TsgcRTCConnectEvent](../types/TsgcRTCConnectEvent.md) | `__property TsgcRTCConnectEvent OnRTCConnect;` | Fired when the data channel is open and ready to send and receive data. |
| `OnRTCMessage: TsgcRTCMessageEvent` | [TsgcRTCMessageEvent](../types/TsgcRTCMessageEvent.md) | `__property TsgcRTCMessageEvent OnRTCMessage;` | Fired when data is received from the remote peer through the data channel. |
| `OnRTCException: TsgcRTCExceptionEvent` | [TsgcRTCExceptionEvent](../types/TsgcRTCExceptionEvent.md) | `__property TsgcRTCExceptionEvent OnRTCException;` | Fired when an exception is raised inside the peer-connection pipeline. |
| `OnLocalDescription: TsgcRTCSDPEvent` | [TsgcRTCSDPEvent](../types/TsgcRTCSDPEvent.md) | `__property TsgcRTCSDPEvent OnLocalDescription;` |  |
| `OnIceCandidate: TsgcRTCIceCandidateEvent` | [TsgcRTCIceCandidateEvent](../types/TsgcRTCIceCandidateEvent.md) | `__property TsgcRTCIceCandidateEvent OnIceCandidate;` |  |
| `OnConnectionStateChange: TsgcRTCConnectionStateEvent` | [TsgcRTCConnectionStateEvent](../types/TsgcRTCConnectionStateEvent.md) | `__property TsgcRTCConnectionStateEvent OnConnectionStateChange;` |  |
| `OnNegotiationNeeded: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnNegotiationNeeded;` |  |
| `OnError: TsgcRTCErrorEvent` | [TsgcRTCErrorEvent](../types/TsgcRTCErrorEvent.md) | `__property TsgcRTCErrorEvent OnError;` |  |
| `OnDataChannel: TsgcRTCDataChannelEvent` | [TsgcRTCDataChannelEvent](../types/TsgcRTCDataChannelEvent.md) | `__property TsgcRTCDataChannelEvent OnDataChannel;` |  |
| `OnTrack: TsgcRTCTrackEvent` | [TsgcRTCTrackEvent](../types/TsgcRTCTrackEvent.md) | `__property TsgcRTCTrackEvent OnTrack;` |  |

## Methods

Delphi

```pascal
procedure Clear;
procedure GatherCandidates;
procedure WriteData(const aText: string);
procedure WriteData(const aBytes: TBytes);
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
void __fastcall WriteData(const System::DynamicArray<System::Byte> aBytes);
void __fastcall CreateOffer();
void __fastcall CreateAnswer();
void __fastcall SetLocalDescription(const UnicodeString aType, const UnicodeString aSDP = '');
void __fastcall SetRemoteDescription(const UnicodeString aType, const UnicodeString aSDP = '');
void __fastcall AddIceCandidate(const UnicodeString aCandidate, const UnicodeString aSdpMid, int aSdpMLineIndex);
void __fastcall RestartIce();
void __fastcall Close();
TsgcRTCDataChannel * __fastcall CreateDataChannel(const UnicodeString aLabel, bool aOrdered = True, int aMaxRetransmits = -1, int aMaxPacketLifeTime = -1, const UnicodeString aProtocol = '');
TsgcRTCTrack * __fastcall AddTrack(TsgcRTCTrackKind aKind, TsgcCodecType aCodec, const UnicodeString aTrackId = '');
void __fastcall RemoveTrack(TsgcRTCTrack * aTrack);
```

| Methods | Description |
| --- | --- |
| `Clear` | Resets the peer-connection state and releases the active channel binding. |
| `GatherCandidates` | Starts the ICE candidate gathering process. |
| `WriteData` | Sends data to the remote peer through the negotiated candidate pair. |

## Method details

### Clear

Resets the peer-connection state and releases the active channel binding.

```pascal
procedure Clear;
```

```cpp
void __fastcall Clear();
```

**Remarks**

Discards the currently nominated candidate pair, the DTLS candidate pair and any TURN channel binding that had been created for the session. Call it before restarting a negotiation, switching rooms, or when the remote peer has disconnected and you want to reuse the same component instance for a new session.

Clear does not close the signalling WebSocket nor release the options; set Active to False on the WebSocket or free the component to tear down the underlying connections.

**Example**

```pascal
// ... remote peer disconnected, reset state and try again
oRTC.Clear;
oRTC.GatherCandidates;
```

### GatherCandidates

Starts the ICE candidate gathering process.

```pascal
procedure GatherCandidates;
```

```cpp
void __fastcall GatherCandidates();
```

**Remarks**

Entry point of the full WebRTC session. The method:

- Connects the internal signalling WebSocket client to the server configured in RTCOptions.WebSocket (firing OnRTCWebSocketBeforeConnect and OnRTCWebSocketConnect).
- Starts the ICE agent, which uses the configured STUN/TURN server to produce host, server-reflexive and relayed candidates. Each candidate is reported through OnRTCLocalCandidate and forwarded to the peer over the signalling channel.
- Triggers SDP negotiation; the local description is raised through OnRTCLocalDescription.

If the signalling WebSocket cannot be reached the method raises an exception; otherwise the handshake runs asynchronously until a candidate pair is nominated and OnRTCConnect is fired.

**Example**

```pascal
oRTC.RTCOptions.WebSocket.Host := 'signal.server.com';
oRTC.RTCOptions.WebSocket.Port := 443;
oRTC.RTCOptions.WebSocket.TLS := True;
oRTC.RTCOptions.ICE.Host := 'turn.server.com';
oRTC.RTCOptions.ICE.Port := 3478;

// ... start signalling + ICE gathering
oRTC.GatherCandidates;
```

### WriteData

Sends data to the remote peer through the negotiated candidate pair.

```pascal
procedure WriteData(const aText: string);
procedure WriteData(const aBytes: TBytes);
```

```cpp
void __fastcall WriteData(const UnicodeString aText);
void __fastcall WriteData(const System::DynamicArray<System::Byte> aBytes);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aText` | `const string` | UTF-8 payload to transmit to the remote peer. |

**Remarks**

Routes the supplied payload through the candidate pair that was nominated by ICE. The transport chosen depends on the remote candidate type:

- **Host / Peer-Reflexive / Server-Reflexive** — the bytes are sent directly to the remote IP and port; if DTLS is enabled in RTCOptions.DTLS the payload is encrypted first.
- **Relay** — the bytes are relayed through the TURN server, using the existing channel binding (SendChannelData) when available or an indication otherwise.

Call WriteData only after OnRTCConnect has fired; writing before a candidate pair is nominated is silently ignored.

**Example**

```pascal
procedure TForm1.oRTCConnect(Sender: TObject;
  const aCandidatePair: TsgcICE_CandidatePair);
begin
  oRTC.WriteData('Hello peer!');
end;
```

