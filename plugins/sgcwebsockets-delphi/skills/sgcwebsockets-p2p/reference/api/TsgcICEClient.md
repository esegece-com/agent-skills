# TsgcICEClient

unit: sgcP2P
Edition: Enterprise

Add `sgcP2P` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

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
void __fastcall SetLocalDescription(TsgcICERTCSdpType * aType, const UnicodeString aRTCSessionDescription);
void __fastcall SetRemoteDescription(TsgcICERTCSdpType * aType, const UnicodeString aRTCSessionDescription);
void __fastcall AddRTCIceCandidate(const UnicodeString aCandidate);
void __fastcall ProcessCandidates();
```

| Methods | Description |
| --- | --- |
| `GatherCandidates` | Starts ICE candidate gathering; each discovered candidate is reported through OnICECandidate. |
| `AddRTCIceCandidate` | Registers a remote ICE candidate received from the peer so it can be paired with the local candidate set. |
| `ProcessCandidates` | Runs ICE connectivity checks against the queued candidate pairs and nominates the first pair that succeeds. |

