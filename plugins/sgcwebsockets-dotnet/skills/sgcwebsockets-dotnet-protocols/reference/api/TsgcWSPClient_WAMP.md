# TsgcWSPClient_WAMP

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets
delphi unit: sgcWebSocket_Protocols

Add `using esegece.sgcWebSockets;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `TsgcTCPComponent_Client Client { get; set; }` | [TsgcTCPComponent_Client](../types/TsgcTCPComponent_Client.md) |
| `string Guid { get; set; }` | `string` |
| `string ID { get; set; }` | `string` |
| `SynchronizationContext MainThreadContext { get; set; }` | `SynchronizationContext` |
| `TwsNotifyEvent NotifyEvents { get; set; }` | [TwsNotifyEvent](../types/TwsNotifyEvent.md) |
| `string Version { get; }` | `string` |

## Events

| Event | Handler |
| --- | --- |
| `OnBeforeHeartBeat` | [TsgcWSBeforeHeartBeatEvent](../types/TsgcWSBeforeHeartBeatEvent.md) |
| `OnBinary` | [TsgcWSBinaryEvent](../types/TsgcWSBinaryEvent.md) |
| `OnCallError` | [TsgcWSWAMPCallErrorEvent](../types/TsgcWSWAMPCallErrorEvent.md) |
| `OnCallProgressResult` | [TsgcWSWAMPCallResultEvent](../types/TsgcWSWAMPCallResultEvent.md) |
| `OnCallResult` | [TsgcWSWAMPCallResultEvent](../types/TsgcWSWAMPCallResultEvent.md) |
| `OnConnect` | [TsgcWSConnectEvent](../types/TsgcWSConnectEvent.md) |
| `OnDisconnect` | [TsgcWSDisconnectEvent](../types/TsgcWSDisconnectEvent.md) |
| `OnError` | [TsgcWSErrorEvent](../types/TsgcWSErrorEvent.md) |
| `OnEvent` | [TsgcWSWAMPEventEvent](../types/TsgcWSWAMPEventEvent.md) |
| `OnException` | [TsgcWSExceptionEvent](../types/TsgcWSExceptionEvent.md) |
| `OnFragmented` | [TsgcWSFragmentedEvent](../types/TsgcWSFragmentedEvent.md) |
| `OnHandshake` | [TsgcWSHandshakeEvent](../types/TsgcWSHandshakeEvent.md) |
| `OnMessage` | [TsgcWSMessageEvent](../types/TsgcWSMessageEvent.md) |
| `OnRawMessage` | [TsgcWSP_OnRawMessage](../types/TsgcWSP_OnRawMessage.md) |
| `OnWAMPCallError` | [TsgcWSWAMPCallErrorEvent](../types/TsgcWSWAMPCallErrorEvent.md) |
| `OnWAMPCallResult` | [TsgcWSWAMPCallResultEvent](../types/TsgcWSWAMPCallResultEvent.md) |
| `OnWAMPEvent` | [TsgcWSWAMPEventEvent](../types/TsgcWSWAMPEventEvent.md) |
| `OnWAMPWelcome` | [TsgcWSWAMPWelcomeEvent](../types/TsgcWSWAMPWelcomeEvent.md) |
| `OnWelcome` | [TsgcWSWAMPWelcomeFullEvent](../types/TsgcWSWAMPWelcomeFullEvent.md) |

## Methods

| Method | Returns |
| --- | --- |
| `void Call(string aCallId, string aProcURI, string aArguments)` | `void` |
| `void CancelCall(string aCallId)` | `void` |
| `void Prefix(string aPrefix, string aURI)` | `void` |
| `void Publish(string aTopicURI, string aEvent, string aExclude, string aEligible)` | `void` |
| `void Subscribe(string aTopicURI)` | `void` |
| `void UnSubscribe(string aTopicURI)` | `void` |

