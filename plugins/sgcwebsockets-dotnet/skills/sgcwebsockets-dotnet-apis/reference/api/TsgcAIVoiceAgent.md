# TsgcAIVoiceAgent

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets
delphi unit: sgcAI_VoiceAgent

Add `using esegece.sgcWebSockets;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `bool Active { get; set; }` | `bool` |
| `TsgcAIVoiceAgent_Audio_Options Audio { get; set; }` | [TsgcAIVoiceAgent_Audio_Options](../types/TsgcAIVoiceAgent_Audio_Options.md) |
| `bool BargeIn { get; set; }` | `bool` |
| `TsgcAIVoiceAgent_Gemini_Options GeminiOptions { get; set; }` | [TsgcAIVoiceAgent_Gemini_Options](../types/TsgcAIVoiceAgent_Gemini_Options.md) |
| `string Instructions { get; set; }` | `string` |
| `TsgcWSAPI_Client_MCP MCPClient { get; set; }` | [TsgcWSAPI_Client_MCP](../types/TsgcWSAPI_Client_MCP.md) |
| `TwsNotifyEvent NotifyEvents { get; set; }` | [TwsNotifyEvent](../types/TwsNotifyEvent.md) |
| `TsgcAIVoiceAgent_OpenAI_Options OpenAIOptions { get; set; }` | [TsgcAIVoiceAgent_OpenAI_Options](../types/TsgcAIVoiceAgent_OpenAI_Options.md) |
| `TsgcAIVoiceAgentProvider Provider { get; set; }` | [TsgcAIVoiceAgentProvider](../types/TsgcAIVoiceAgentProvider.md) |
| `TsgcAIVoiceAgentTools Tools { get; set; }` | [TsgcAIVoiceAgentTools](../types/TsgcAIVoiceAgentTools.md) |
| `TsgcAIVoiceAgent_Transcription_Options Transcription { get; set; }` | [TsgcAIVoiceAgent_Transcription_Options](../types/TsgcAIVoiceAgent_Transcription_Options.md) |
| `TsgcAIVoiceAgentTransport Transport { get; set; }` | [TsgcAIVoiceAgentTransport](../types/TsgcAIVoiceAgentTransport.md) |
| `TsgcAIVoiceAgent_TurnDetection_Options TurnDetection { get; set; }` | [TsgcAIVoiceAgent_TurnDetection_Options](../types/TsgcAIVoiceAgent_TurnDetection_Options.md) |

## Events

| Event | Handler |
| --- | --- |
| `OnAudioOutput` | [TsgcAIVoiceAgentAudioEvent](../types/TsgcAIVoiceAgentAudioEvent.md) |
| `OnBargeIn` | `EventHandler` |
| `OnConnect` | `EventHandler` |
| `OnDisconnect` | `EventHandler` |
| `OnError` | [TsgcAIVoiceAgentErrorEvent](../types/TsgcAIVoiceAgentErrorEvent.md) |
| `OnRawMessage` | [TsgcAIVoiceAgentSessionTextEvent](../types/TsgcAIVoiceAgentSessionTextEvent.md) |
| `OnSessionCreated` | [TsgcAIVoiceAgentSessionEvent](../types/TsgcAIVoiceAgentSessionEvent.md) |
| `OnToolCall` | [TsgcAIVoiceAgentToolCallEvent](../types/TsgcAIVoiceAgentToolCallEvent.md) |
| `OnTranscript` | [TsgcAIVoiceAgentTranscriptEvent](../types/TsgcAIVoiceAgentTranscriptEvent.md) |
| `OnTurnEnded` | [TsgcAIVoiceAgentTurnEndEvent](../types/TsgcAIVoiceAgentTurnEndEvent.md) |
| `OnTurnStarted` | [TsgcAIVoiceAgentTurnEvent](../types/TsgcAIVoiceAgentTurnEvent.md) |

## Methods

| Method | Returns |
| --- | --- |
| `void CommitAudio()` | `void` |
| `void CreateResponse()` | `void` |
| `void Dispose()` | `void` |
| `void Interrupt()` | `void` |
| `void SendAudio(byte[] aData)` | `void` |
| `void SendText(string aText)` | `void` |
| `void Start()` | `void` |
| `void Stop()` | `void` |

