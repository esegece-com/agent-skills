# TsgcICEClient

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets
delphi unit: sgcP2P

Add `using esegece.sgcWebSockets;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `TsgcICEClient_Options ICEOptions { get; set; }` | [TsgcICEClient_Options](../types/TsgcICEClient_Options.md) |
| `TsgcICEServers ICEServers { get; set; }` | [TsgcICEServers](../types/TsgcICEServers.md) |
| `string LastError { get; }` | `string` |
| `TsgcICE_RTCSessionDescription LocalDescription { get; set; }` | [TsgcICE_RTCSessionDescription](../types/TsgcICE_RTCSessionDescription.md) |
| `TwsNotifyEvent NotifyEvents { get; set; }` | [TwsNotifyEvent](../types/TwsNotifyEvent.md) |
| `bool QueueMessages { get; set; }` | `bool` |
| `TsgcICE_RTCSessionDescription RemoteDescription { get; set; }` | [TsgcICE_RTCSessionDescription](../types/TsgcICE_RTCSessionDescription.md) |
| `TsgcTURNClient_Base TURNClient { get; set; }` | [TsgcTURNClient_Base](../types/TsgcTURNClient_Base.md) |
| `string Version { get; }` | `string` |

## Events

| Event | Handler |
| --- | --- |
| `OnBinary` | [TsgcWSBinaryEvent](../types/TsgcWSBinaryEvent.md) |
| `OnConnect` | [TsgcWSConnectEvent](../types/TsgcWSConnectEvent.md) |
| `OnDisconnect` | [TsgcWSDisconnectEvent](../types/TsgcWSDisconnectEvent.md) |
| `OnError` | [TsgcWSErrorEvent](../types/esegece.sgcWebSockets.TsgcWSErrorEvent.md) |
| `OnException` | [TsgcExceptionEvent](../types/TsgcExceptionEvent.md) |
| `OnFragmented` | [TsgcWSFragmentedEvent](../types/TsgcWSFragmentedEvent.md) |
| `OnMessage` | [TsgcWSMessageEvent](../types/TsgcWSMessageEvent.md) |
| `OnQueueDrained` | [TsgcWSQueueDrainedEvent](../types/TsgcWSQueueDrainedEvent.md) |
| `OnSendBufferFull` | [TsgcWSSendBufferFullEvent](../types/TsgcWSSendBufferFullEvent.md) |

## Methods

| Method | Returns |
| --- | --- |
| `void AddRTCIceCandidate(string aCandidate)` | `void` |
| `void Dispose()` | `void` |
| `void GatherCandidates()` | `void` |
| `void ProcessCandidates()` | `void` |
| `void QueueClear()` | `void` |
| `void SetLocalDescription(TsgcICERTCSdpType aType, string aRTCSessionDescription)` | `void` |
| `void SetNotifyEvents(TwsNotifyEvent Value)` | `void` |
| `void SetRemoteDescription(TsgcICERTCSdpType aType, string aRTCSessionDescription)` | `void` |

