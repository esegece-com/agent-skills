# TsgcAIVoiceAgent

unit: sgcAI_VoiceAgent
Edition: Enterprise

Add `sgcAI_VoiceAgent` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `Active: Boolean` | `Boolean` | `__property bool Active;` | Starts or stops the voice session. |
| `Provider: TsgcAIVoiceAgentProvider` | [TsgcAIVoiceAgentProvider](../types/TsgcAIVoiceAgentProvider.md) | `__property TsgcAIVoiceAgentProvider Provider;` | AI provider of the realtime session: OpenAI Realtime or Gemini Live. |
| `Transport: TsgcAIVoiceAgentTransport` | [TsgcAIVoiceAgentTransport](../types/TsgcAIVoiceAgentTransport.md) | `__property TsgcAIVoiceAgentTransport Transport;` | Connection used to reach the provider: WebSocket or WebRTC. |
| `OpenAIOptions: TsgcAIVoiceAgent_OpenAI_Options` | [TsgcAIVoiceAgent_OpenAI_Options](../types/TsgcAIVoiceAgent_OpenAI_Options.md) | `__property TsgcAIVoiceAgent_OpenAI_Options * OpenAIOptions;` | Credentials, model and voice used when Provider is vapOpenAI. |
| `GeminiOptions: TsgcAIVoiceAgent_Gemini_Options` | [TsgcAIVoiceAgent_Gemini_Options](../types/TsgcAIVoiceAgent_Gemini_Options.md) | `__property TsgcAIVoiceAgent_Gemini_Options * GeminiOptions;` | Credentials, model and voice used when Provider is vapGemini. |
| `Instructions: string` | `string` | `__property UnicodeString Instructions;` | System instructions of the agent: role, language, tone and rules. |
| `TurnDetection: TsgcAIVoiceAgent_TurnDetection_Options` | [TsgcAIVoiceAgent_TurnDetection_Options](../types/TsgcAIVoiceAgent_TurnDetection_Options.md) | `__property TsgcAIVoiceAgent_TurnDetection_Options * TurnDetection;` | How the end of a user turn is detected: server VAD, semantic VAD, client VAD or manual. |
| `Transcription: TsgcAIVoiceAgent_Transcription_Options` | [TsgcAIVoiceAgent_Transcription_Options](../types/TsgcAIVoiceAgent_Transcription_Options.md) | `__property TsgcAIVoiceAgent_Transcription_Options * Transcription;` | Transcription of the user speech and of the agent answers. |
| `Audio: TsgcAIVoiceAgent_Audio_Options` | [TsgcAIVoiceAgent_Audio_Options](../types/TsgcAIVoiceAgent_Audio_Options.md) | `__property TsgcAIVoiceAgent_Audio_Options * Audio;` | Audio format of SendAudio and OnAudioOutput, and use of the local microphone and speaker. |
| `BargeIn: Boolean` | `Boolean` | `__property bool BargeIn;` | Stops the agent as soon as the user starts talking. |
| `Tools: TsgcAIVoiceAgentTools` | [TsgcAIVoiceAgentTools](../types/TsgcAIVoiceAgentTools.md) | `__property TsgcAIVoiceAgentTools * Tools;` | Functions the agent can call, handled in OnToolCall. |
| `MCPClient: TsgcWSAPI_Client_MCP` | [TsgcWSAPI_Client_MCP](../types/TsgcWSAPI_Client_MCP.md) | `__property TsgcWSAPI_Client_MCP * MCPClient;` | MCP client whose tools the agent can call. |
| `NotifyEvents: TwsNotifyEvent` | [TwsNotifyEvent](../types/TwsNotifyEvent.md) | `__property TwsNotifyEvent NotifyEvents;` | Thread in which the events are raised. |
| `Version: String (read-only)` | `String` | `__property UnicodeString Version /* read-only */;` | Read-only component version string. |

## Events

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `OnConnect: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnConnect;` | Fired when the connection with the provider is open. |
| `OnDisconnect: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnDisconnect;` | Fired when the session is closed. |
| `OnError: TsgcAIVoiceAgentErrorEvent` | [TsgcAIVoiceAgentErrorEvent](../types/TsgcAIVoiceAgentErrorEvent.md) | `__property TsgcAIVoiceAgentErrorEvent OnError;` | Fired when the provider, the transport, the audio device or a tool reports an error. |
| `OnSessionCreated: TsgcAIVoiceAgentSessionEvent` | [TsgcAIVoiceAgentSessionEvent](../types/TsgcAIVoiceAgentSessionEvent.md) | `__property TsgcAIVoiceAgentSessionEvent OnSessionCreated;` | Fired when the provider has created the session. |
| `OnTurnStarted: TsgcAIVoiceAgentTurnEvent` | [TsgcAIVoiceAgentTurnEvent](../types/TsgcAIVoiceAgentTurnEvent.md) | `__property TsgcAIVoiceAgentTurnEvent OnTurnStarted;` | Fired when the user starts talking or the agent starts answering. |
| `OnTurnEnded: TsgcAIVoiceAgentTurnEndEvent` | [TsgcAIVoiceAgentTurnEndEvent](../types/TsgcAIVoiceAgentTurnEndEvent.md) | `__property TsgcAIVoiceAgentTurnEndEvent OnTurnEnded;` | Fired when the user stops talking or the agent finishes its answer. |
| `OnTranscript: TsgcAIVoiceAgentTranscriptEvent` | [TsgcAIVoiceAgentTranscriptEvent](../types/TsgcAIVoiceAgentTranscriptEvent.md) | `__property TsgcAIVoiceAgentTranscriptEvent OnTranscript;` | Fired with the text of what the user and the agent say. |
| `OnAudioOutput: TsgcAIVoiceAgentAudioEvent` | [TsgcAIVoiceAgentAudioEvent](../types/TsgcAIVoiceAgentAudioEvent.md) | `__property TsgcAIVoiceAgentAudioEvent OnAudioOutput;` | Fired with every chunk of audio of the agent. |
| `OnToolCall: TsgcAIVoiceAgentToolCallEvent` | [TsgcAIVoiceAgentToolCallEvent](../types/TsgcAIVoiceAgentToolCallEvent.md) | `__property TsgcAIVoiceAgentToolCallEvent OnToolCall;` | Fired when the model calls a tool. |
| `OnBargeIn: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnBargeIn;` | Fired when the user interrupts the agent. |
| `OnRawMessage: TsgcAIVoiceAgentSessionTextEvent` | [TsgcAIVoiceAgentSessionTextEvent](../types/TsgcAIVoiceAgentSessionTextEvent.md) | `__property TsgcAIVoiceAgentSessionTextEvent OnRawMessage;` | Fired with every JSON message received from the provider. |

## Methods

Delphi

```pascal
procedure Start;
procedure Stop;
procedure SendAudio(const aData: TBytes);
procedure SendText(const aText: string);
procedure Interrupt;
procedure CommitAudio;
procedure CreateResponse;
```

C++Builder

```cpp
void __fastcall Start();
void __fastcall Stop();
void __fastcall SendAudio(const System::DynamicArray<System::Byte> aData);
void __fastcall SendText(const UnicodeString aText);
void __fastcall Interrupt();
void __fastcall CommitAudio();
void __fastcall CreateResponse();
```

| Methods | Description |
| --- | --- |
| `Start` | Connects to the provider and starts the conversation. |
| `Stop` | Closes the session and releases the audio device. |
| `SendAudio` | Sends user audio when the application captures it itself. |
| `SendText` | Sends a text message as a user turn. |
| `Interrupt` | Stops the current answer of the agent (manual barge-in). |
| `CommitAudio` | Ends the user turn with the audio sent so far. |
| `CreateResponse` | Asks the agent to answer now. |

