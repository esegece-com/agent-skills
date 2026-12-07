# TsgcICEClient

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets
delphi unit: sgcP2P

Add `using esegece.sgcWebSockets;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Overview

ICEOptions.

**TsgcICEClient** is the client that implements the ICE protocol and allows you to send allocation requests to TURN servers. The client requires the TsgcTURNClient and a TsgcWebSocketClient.

### Configuration

The ICE client has the following properties

- **ICEOptions.CheckList.MaxCandidates:** is the max number of candidates that can handle the client, by default 100.
- **ICEOptions.GatherCandidates.STUN:** by default true, will obtain the candidates using the STUN protocol (reflexive address).
- **ICEOptions.GatherCandidates.TURN:** by default true, will obtain the candidates using the TURN protocol (relayed address).

The ICE client requires a **TURN client** to gather the candidates, so link a TsgcTURNClient to the TURN property of TsgcICEClient before calling the method **GatherCandidates**. You can obtain more information about how to configure the TURN client.

```csharp
    TsgcICEClient oICE = new TsgcICEClient();
    TsgcTURNClient oTURN = new TsgcTURNClient();
    oTURN.Host = "www.esegece.com";
    oTURN.Port = 3478;
    oTURN.TURNOptions.Authentication.Credentials = stauLongTermCredential;
    oTURN.TURNOptions.Authentication.Username = "sgc";
    oTURN.TURNOptions.Authentication.Password = "secret";
    oICE.GatherCandidates();
```

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `TsgcICEClient_Options ICEOptions { get; set; }` | [TsgcICEClient_Options](../types/TsgcICEClient_Options.md) | ICE agent policies covering candidate gathering sources and the connectivity check list limits. |
| `TsgcICEServers ICEServers { get; set; }` | [TsgcICEServers](../types/TsgcICEServers.md) | |
| `string LastError { get; }` | `string` | |
| `TsgcICE_RTCSessionDescription LocalDescription { get; set; }` | [TsgcICE_RTCSessionDescription](../types/TsgcICE_RTCSessionDescription.md) | |
| `TwsNotifyEvent NotifyEvents { get; set; }` | [TwsNotifyEvent](../types/TwsNotifyEvent.md) | |
| `bool QueueMessages { get; set; }` | `bool` | |
| `TsgcICE_RTCSessionDescription RemoteDescription { get; set; }` | [TsgcICE_RTCSessionDescription](../types/TsgcICE_RTCSessionDescription.md) | |
| `TsgcTURNClient_Base TURNClient { get; set; }` | [TsgcTURNClient_Base](../types/TsgcTURNClient_Base.md) | TURN client used to allocate relayed transport addresses and obtain relay candidates during ICE gathering. |
| `string Version { get; }` | `string` | Read-only build version of the sgcWebSockets component library. |

## Events

| Event | Handler | Description |
| --- | --- | --- |
| `OnBinary` | [TsgcWSBinaryEvent](../types/TsgcWSBinaryEvent.md) | |
| `OnConnect` | [TsgcWSConnectEvent](../types/TsgcWSConnectEvent.md) | |
| `OnDisconnect` | [TsgcWSDisconnectEvent](../types/TsgcWSDisconnectEvent.md) | |
| `OnError` | [TsgcWSErrorEvent](../types/esegece.sgcWebSockets.TsgcWSErrorEvent.md) | |
| `OnException` | [TsgcExceptionEvent](../types/TsgcExceptionEvent.md) | |
| `OnFragmented` | [TsgcWSFragmentedEvent](../types/TsgcWSFragmentedEvent.md) | |
| `OnMessage` | [TsgcWSMessageEvent](../types/TsgcWSMessageEvent.md) | |
| `OnQueueDrained` | [TsgcWSQueueDrainedEvent](../types/TsgcWSQueueDrainedEvent.md) | |
| `OnSendBufferFull` | [TsgcWSSendBufferFullEvent](../types/TsgcWSSendBufferFullEvent.md) | |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `void AddRTCIceCandidate(string aCandidate)` | `void` | Registers a remote ICE candidate received from the peer so it can be paired with the local candidate set. |
| `void Dispose()` | `void` | |
| `void GatherCandidates()` | `void` | Starts ICE candidate gathering; each discovered candidate is reported through OnICECandidate. |
| `void ProcessCandidates()` | `void` | Runs ICE connectivity checks against the queued candidate pairs and nominates the first pair that succeeds. |
| `void QueueClear()` | `void` | |
| `void SetLocalDescription(TsgcICERTCSdpType aType, string aRTCSessionDescription)` | `void` | |
| `void SetNotifyEvents(TwsNotifyEvent Value)` | `void` | |
| `void SetRemoteDescription(TsgcICERTCSdpType aType, string aRTCSessionDescription)` | `void` | |

## Method details

### AddRTCIceCandidate

Registers a remote ICE candidate received from the peer so it can be paired with the local candidate set.

```csharp
void AddRTCIceCandidate(string aCandidate);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aCandidate` | `string` | SDP candidate attribute (RFC 8839 / RFC 5245) received from the remote peer, for example `candidate:1 1 UDP 2122252543 192.0.2.1 54321 typ host`. |

**Remarks**

Call this method for every remote candidate received through the signalling channel (for example the `onicecandidate` message emitted by a browser WebRTC peer). The string is parsed into a `TsgcICE_Candidate` record and added to the remote candidate list. The ICE agent then builds candidate pairs (local x remote) ordered by priority, ready for connectivity checks.

Call ProcessCandidates once both sides have exchanged their candidates to start the STUN binding checks. Trickle ICE is supported: candidates may be added at any time and new pairs are scheduled as they arrive.

### GatherCandidates

Starts ICE candidate gathering; each discovered candidate is reported through OnICECandidate.

```csharp
void GatherCandidates();
```

**Remarks**

Launches the ICE gathering phase described in RFC 8445 section 5.1. The client enumerates **host** candidates from every local network interface and, when ICEOptions.GatherCandidates.STUN is enabled, obtains **server-reflexive** candidates by probing the configured STUN/TURN server. If ICEOptions.GatherCandidates.TURN is enabled and a TURNClient is attached, an allocation request yields a **relayed** candidate.

Each candidate is reported asynchronously via the OnICECandidate event so it can be forwarded to the remote peer through your signalling channel (typical WebRTC flow). Errors during gathering surface in OnICECandidateError.

### ProcessCandidates

Runs ICE connectivity checks against the queued candidate pairs and nominates the first pair that succeeds.

```csharp
void ProcessCandidates();
```

**Remarks**

Starts the ICE connectivity-check phase (RFC 8445 section 6). The agent walks the ordered check list built from local candidates (gathered by GatherCandidates) and remote candidates (added through AddRTCIceCandidate), sending STUN binding requests over each pair. Incoming binding requests are reported via OnICEReceiveBindingRequest; peer responses trigger either OnICECandidatePairNominated (pair validated and selected for media) or OnICECandidatePairFailed.

Pacing, retransmission and the maximum number of active pairs are bounded by ICEOptions.CheckList.MaxCandidatePairs. Call the method once both sides have exchanged candidates; with trickle ICE you may also call it each time new remote candidates arrive.

