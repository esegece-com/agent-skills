# TsgcWSAPI_OpenAI

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets
delphi unit: sgcWebSocket_APIs

Add `using esegece.sgcWebSockets;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `TsgcTCPComponent_Client Client { get; set; }` | [TsgcTCPComponent_Client](../types/TsgcTCPComponent_Client.md) |
| `string ID { get; set; }` | `string` |
| `SynchronizationContext MainThreadContext { get; set; }` | `SynchronizationContext` |
| `TwsNotifyEvent NotifyEvents { get; set; }` | [TwsNotifyEvent](../types/TwsNotifyEvent.md) |
| `TsgcWSOpenAI_Options OpenAIOptions { get; set; }` | [TsgcWSOpenAI_Options](../types/TsgcWSOpenAI_Options.md) |
| `bool RawMessages { get; set; }` | `bool` |
| `string Version { get; }` | `string` |

## Events

| Event | Handler |
| --- | --- |
| `OnBeforeHeartBeat` | [TsgcWSBeforeHeartBeatEvent](../types/TsgcWSBeforeHeartBeatEvent.md) |
| `OnBinary` | [TsgcWSBinaryEvent](../types/TsgcWSBinaryEvent.md) |
| `OnConnect` | [TsgcWSOpenAIConnectEvent](../types/TsgcWSOpenAIConnectEvent.md) |
| `OnConnectChanged` | [TsgcWSOpenAIConnectEvent](../types/TsgcWSOpenAIConnectEvent.md) |
| `OnDisconnect` | [TsgcWSOpenAIDisconnectEvent](../types/TsgcWSOpenAIDisconnectEvent.md) |
| `OnDisconnectChanged` | [TsgcWSOpenAIDisconnectEvent](../types/TsgcWSOpenAIDisconnectEvent.md) |
| `OnError` | [TsgcWSOpenAIErrorEvent](../types/TsgcWSOpenAIErrorEvent.md) |
| `OnEvent` | [TsgcWSOpenAIEventEvent](../types/TsgcWSOpenAIEventEvent.md) |
| `OnException` | [TsgcWSOpenAIExceptionEvent](../types/TsgcWSOpenAIExceptionEvent.md) |
| `OnFragmented` | [TsgcWSFragmentedEvent](../types/TsgcWSFragmentedEvent.md) |
| `OnHTTPException` | [TsgcWSOpenAIHTTPExceptionEvent](../types/TsgcWSOpenAIHTTPExceptionEvent.md) |
| `OnHandshake` | [TsgcWSHandshakeEvent](../types/TsgcWSHandshakeEvent.md) |
| `OnMessage` | [TsgcWSMessageEvent](../types/TsgcWSMessageEvent.md) |
| `OnOpenAIAudioTranscriptionCompleted` | [TsgcWSOpenAIAudioTranscriptionCompletedEvent](../types/TsgcWSOpenAIAudioTranscriptionCompletedEvent.md) |
| `OnOpenAIAudioTranscriptionDelta` | [TsgcWSOpenAIAudioTranscriptionDeltaEvent](../types/TsgcWSOpenAIAudioTranscriptionDeltaEvent.md) |
| `OnOpenAIError` | [TsgcWSOpenAIErrorEvent](../types/TsgcWSOpenAIErrorEvent.md) |

## Methods

| Method | Returns |
| --- | --- |
| `void Connect(TsgcWSConnection aClient)` | `void` |
| `void Disconnect()` | `void` |
| `int UpdateSession()` | `int` |

