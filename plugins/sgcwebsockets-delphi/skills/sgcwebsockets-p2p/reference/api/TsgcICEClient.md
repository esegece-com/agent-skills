# TsgcICEClient

unit: sgcP2P
Edition: Enterprise

Add `sgcP2P` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

ICEOptions.

**TsgcICEClient** is the client that implements the ICE protocol and allows you to send allocation requests to TURN servers. The client requires the TsgcTURNClient and a TsgcWebSocketClient.

### Configuration

The ICE client has the following properties

- **ICEOptions.CheckList.MaxCandidates:** is the max number of candidates that can handle the client, by default 100.
- **ICEOptions.GatherCandidates.STUN:** by default true, will obtain the candidates using the STUN protocol (reflexive address).
- **ICEOptions.GatherCandidates.TURN:** by default true, will obtain the candidates using the TURN protocol (relayed address).

The ICE client requires a **TURN client** to gather the candidates, so link a TsgcTURNClient to the TURN property of TsgcICEClient before calling the method **GatherCandidates**. You can obtain more information about how to configure the TURN client.

```pascal
    oICE := TsgcICEClient.Create(nil);
    oTURN := TsgcTURNClient.Create(nil);
    oTURN.Host := 'www.esegece.com';
    oTURN.Port := 3478;
    oTURN.TURNOptions.Authentication.Credentials := stauLongTermCredential;
    oTURN.TURNOptions.Authentication.Username := 'sgc';
    oTURN.TURNOptions.Authentication.Password := 'secret';
    oICE.GatherCandidates();
```

```cpp
    TsgcICEClient *oICE = new TsgcICEClient();
    TsgcTURNClient *oTURN = new TsgcTURNClient();
    oTURN->Host = "www.esegece.com";
    oTURN->Port = 3478;
    oTURN->TURNOptions->Authentication->Credentials = stauLongTermCredential;
    oTURN->TURNOptions->Authentication->Username = "sgc";
    oTURN->TURNOptions->Authentication->Password = "secret";
    oICE->GatherCandidates();
```

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `TURNClient: TsgcTURNClient_Base` | [TsgcTURNClient_Base](../types/TsgcTURNClient_Base.md) | `__property TsgcTURNClient_Base * TURNClient;` | TURN client used to allocate relayed transport addresses and obtain relay candidates during ICE gathering. |
| `ICEOptions: TsgcICEClient_Options` | [TsgcICEClient_Options](../types/TsgcICEClient_Options.md) | `__property TsgcICEClient_Options * ICEOptions;` | ICE agent policies covering candidate gathering sources and the connectivity check list limits. |
| `ICEServers: TsgcICEServers` | [TsgcICEServers](../types/TsgcICEServers.md) | `__property TsgcICEServers * ICEServers;` |  |
| `Version: String (read-only)` | `String` | `__property UnicodeString Version /* read-only */;` | Read-only build version of the sgcWebSockets component library. |
| `LocalDescription: TsgcICE_RTCSessionDescription` | [TsgcICE_RTCSessionDescription](../types/TsgcICE_RTCSessionDescription.md) | `__property TsgcICE_RTCSessionDescription * LocalDescription;` |  |
| `RemoteDescription: TsgcICE_RTCSessionDescription` | [TsgcICE_RTCSessionDescription](../types/TsgcICE_RTCSessionDescription.md) | `__property TsgcICE_RTCSessionDescription * RemoteDescription;` |  |

## Events

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `OnICECandidate: TsgcICECandidateEvent` | [TsgcICECandidateEvent](../types/TsgcICECandidateEvent.md) | `__property TsgcICECandidateEvent OnICECandidate;` | Fires once per local candidate discovered during gathering; forward the candidate to the remote peer via signalling. |
| `OnICECandidateError: TsgcICECandidateErrorEvent` | [TsgcICECandidateErrorEvent](../types/TsgcICECandidateErrorEvent.md) | `__property TsgcICECandidateErrorEvent OnICECandidateError;` | Fires when candidate gathering fails for a specific STUN or TURN probe; inspect the error details to diagnose. |
| `OnICECandidatePairNominated: TsgcICECandidatePairNominatedEvent` | [TsgcICECandidatePairNominatedEvent](../types/TsgcICECandidatePairNominatedEvent.md) | `__property TsgcICECandidatePairNominatedEvent OnICECandidatePairNominated;` | Fires when a candidate pair passes connectivity checks and is nominated as the selected path for the session. |
| `OnICECandidatePairFailed: TsgcICECandidatePairFailedEvent` | [TsgcICECandidatePairFailedEvent](../types/TsgcICECandidatePairFailedEvent.md) | `__property TsgcICECandidatePairFailedEvent OnICECandidatePairFailed;` | Fires when a candidate pair fails connectivity checks; the pair is dropped and the next one in the check list is tried. |
| `OnICEReceiveBindingRequest: TsgcICEReceiveBindingRequestEvent` | [TsgcICEReceiveBindingRequestEvent](../types/TsgcICEReceiveBindingRequestEvent.md) | `__property TsgcICEReceiveBindingRequestEvent OnICEReceiveBindingRequest;` | Fires for each STUN binding request received from the peer during connectivity checks; set Accept to allow the probe. |
| `OnICEException: TsgcICEExceptionEvent` | [TsgcICEExceptionEvent](../types/TsgcICEExceptionEvent.md) | `__property TsgcICEExceptionEvent OnICEException;` | Fires when an unhandled internal exception is raised while processing ICE candidates or connectivity checks. |

## Methods

Delphi

```pascal
procedure GatherCandidates;
procedure SetLocalDescription(aType: TsgcICERTCSdpType; const aRTCSessionDescription: string);
procedure SetRemoteDescription(aType: TsgcICERTCSdpType; const aRTCSessionDescription: string);
procedure AddRTCIceCandidate(const aCandidate: string);
procedure ProcessCandidates;
```

C++Builder

```cpp
void __fastcall GatherCandidates();
void __fastcall SetLocalDescription(TsgcICERTCSdpType aType, const UnicodeString aRTCSessionDescription);
void __fastcall SetRemoteDescription(TsgcICERTCSdpType aType, const UnicodeString aRTCSessionDescription);
void __fastcall AddRTCIceCandidate(const UnicodeString aCandidate);
void __fastcall ProcessCandidates();
```

| Methods | Description |
| --- | --- |
| `GatherCandidates` | Starts ICE candidate gathering; each discovered candidate is reported through OnICECandidate. |
| `AddRTCIceCandidate` | Registers a remote ICE candidate received from the peer so it can be paired with the local candidate set. |
| `ProcessCandidates` | Runs ICE connectivity checks against the queued candidate pairs and nominates the first pair that succeeds. |

## Method details

### GatherCandidates

Starts ICE candidate gathering; each discovered candidate is reported through OnICECandidate.

```pascal
procedure GatherCandidates;
```

```cpp
void __fastcall GatherCandidates();
```

**Remarks**

Launches the ICE gathering phase described in RFC 8445 section 5.1. The client enumerates **host** candidates from every local network interface and, when ICEOptions.GatherCandidates.STUN is enabled, obtains **server-reflexive** candidates by probing the configured STUN/TURN server. If ICEOptions.GatherCandidates.TURN is enabled and a TURNClient is attached, an allocation request yields a **relayed** candidate.

Each candidate is reported asynchronously via the OnICECandidate event so it can be forwarded to the remote peer through your signalling channel (typical WebRTC flow). Errors during gathering surface in OnICECandidateError.

**Example**

```pascal
oICE := TsgcICEClient.Create(nil);
oICE.TURNClient := oTURN;
oICE.OnICECandidate := OnICECandidateHandler;
oICE.GatherCandidates;
```

### AddRTCIceCandidate

Registers a remote ICE candidate received from the peer so it can be paired with the local candidate set.

```pascal
procedure AddRTCIceCandidate(const aCandidate: string);
```

```cpp
void __fastcall AddRTCIceCandidate(const UnicodeString aCandidate);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aCandidate` | `const string` | SDP candidate attribute (RFC 8839 / RFC 5245) received from the remote peer, for example `candidate:1 1 UDP 2122252543 192.0.2.1 54321 typ host`. |

**Remarks**

Call this method for every remote candidate received through the signalling channel (for example the `onicecandidate` message emitted by a browser WebRTC peer). The string is parsed into a `TsgcICE_Candidate` record and added to the remote candidate list. The ICE agent then builds candidate pairs (local x remote) ordered by priority, ready for connectivity checks.

Call ProcessCandidates once both sides have exchanged their candidates to start the STUN binding checks. Trickle ICE is supported: candidates may be added at any time and new pairs are scheduled as they arrive.

**Example**

```pascal
// remote candidate received via your signalling channel (WebSocket, SSE, ...)
oICE.AddRTCIceCandidate('candidate:1 1 UDP 2122252543 192.0.2.1 54321 typ host');
oICE.AddRTCIceCandidate('candidate:2 1 UDP 1686052607 198.51.100.7 40000 typ srflx raddr 10.0.0.5 rport 54321');
oICE.ProcessCandidates;
```

### ProcessCandidates

Runs ICE connectivity checks against the queued candidate pairs and nominates the first pair that succeeds.

```pascal
procedure ProcessCandidates;
```

```cpp
void __fastcall ProcessCandidates();
```

**Remarks**

Starts the ICE connectivity-check phase (RFC 8445 section 6). The agent walks the ordered check list built from local candidates (gathered by GatherCandidates) and remote candidates (added through AddRTCIceCandidate), sending STUN binding requests over each pair. Incoming binding requests are reported via OnICEReceiveBindingRequest; peer responses trigger either OnICECandidatePairNominated (pair validated and selected for media) or OnICECandidatePairFailed.

Pacing, retransmission and the maximum number of active pairs are bounded by ICEOptions.CheckList.MaxCandidatePairs. Call the method once both sides have exchanged candidates; with trickle ICE you may also call it each time new remote candidates arrive.

**Example**

```pascal
oICE.OnICECandidatePairNominated := OnPairNominated;
oICE.OnICECandidatePairFailed    := OnPairFailed;
oICE.ProcessCandidates;
```

