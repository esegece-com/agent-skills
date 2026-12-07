# TsgcAIVoiceAgent

unit: sgcAI_VoiceAgent
Edition: Enterprise

Add `sgcAI_VoiceAgent` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

Realtime voice agent: listens, detects turns, talks back and calls tools, with OpenAI Realtime or Gemini Live.

TsgcAIVoiceAgent holds a spoken conversation between a user and an AI model. It captures the microphone, streams the audio to the provider, detects when the user has finished talking, plays the spoken answer, stops talking when the user interrupts, transcribes both sides and runs the tools the model asks for. One component covers both providers, **OpenAI Realtime** (GA API) and **Gemini Live**, and two transports, WebSocket and WebRTC.

### How It Works

- Start connects to the Provider with the selected Transport, sends the Instructions, voice, turn detection and tools, and opens the microphone and the speaker.
- The user audio is streamed to the provider. The end of the user turn is detected by the provider (server or semantic VAD), locally (client VAD) or by the application (manual), see TurnDetection.
- The answer is played on the speaker and delivered through OnAudioOutput; the words of both sides arrive in OnTranscript.
- When the user talks over the agent, the answer is stopped at once (BargeIn).
- Tool calls are answered in OnToolCall or automatically by a linked MCP client.

### Providers and Transports

| **Provider** | **WebSocket** | **WebRTC** | **Wire audio** |
| --- | --- | --- | --- |
| vapOpenAI (OpenAI Realtime) | Yes | Yes (P2P/WebRTC edition) | PCM16 24 kHz, or G.711 8 kHz directly |
| vapGemini (Gemini Live) | Yes | No | PCM16 16 kHz in, 24 kHz out |

The application always works in the format of Audio.Format (PCM16 at 8, 16, 24 or 48 kHz, or G.711 mu-law or A-law at 8 kHz) and the component converts to the format of the provider.

### Supported Platforms

| **Platform** | **Microphone and speaker** | **Notes** |
| --- | --- | --- |
| Windows | Yes (waveIn / waveOut) |  |
| Android | Yes | The application must request the RECORD_AUDIO permission at runtime before Start. |
| iOS | Yes | Add NSMicrophoneUsageDescription to the Info.plist of the application. |
| Linux, macOS | No | Set Audio.UseDevice to False and exchange the audio with SendAudio and OnAudioOutput. |

### Quick Start

```pascal
uses
  sgcAI_VoiceAgent, sgcAI_VoiceAgent_Types;

oVoice := TsgcAIVoiceAgent.Create(nil);
oVoice.Provider := vapOpenAI;
oVoice.OpenAIOptions.ApiKey := 'API_KEY';
oVoice.OpenAIOptions.Voice := 'alloy';
oVoice.Instructions := 'You are a friendly assistant. Answer briefly.';
oVoice.OnTranscript := oVoiceTranscript;
oVoice.OnError := oVoiceError;
oVoice.Start;
```

```cpp
#include "sgcAI_VoiceAgent.hpp"
#include "sgcAI_VoiceAgent_Types.hpp"

oVoice = new TsgcAIVoiceAgent(NULL);
oVoice->Provider = vapOpenAI;
oVoice->OpenAIOptions->ApiKey = "API_KEY";
oVoice->OpenAIOptions->Voice = "alloy";
oVoice->Instructions = "You are a friendly assistant. Answer briefly.";
oVoice->OnTranscript = oVoiceTranscript;
oVoice->OnError = oVoiceError;
oVoice->Start();
```

```pascal
procedure TForm1.oVoiceTranscript(Sender: TObject;
  aRole: TsgcAIVoiceAgentRole; const aText: string; aFinal: Boolean);
begin
  if aFinal then
  begin
    if aRole = varUser then
      Memo1.Lines.Add('You: ' + aText)
    else
      Memo1.Lines.Add('Agent: ' + aText);
  end;
end;
```

```cpp
void __fastcall TForm1::oVoiceTranscript(TObject *Sender,
  TsgcAIVoiceAgentRole aRole, const String aText, bool aFinal)
{
  if (aFinal)
  {
    if (aRole == varUser)
      Memo1->Lines->Add("You: " + aText);
    else
      Memo1->Lines->Add("Agent: " + aText);
  }
}
```

**Events**

- OnConnect: Fired when the connection with the provider is open.
- OnDisconnect: Fired when the session is closed.
- OnError: Fired when the provider, the transport, the audio device or a tool reports an error.
- OnSessionCreated: Fired when the provider has created the session.
- OnTurnStarted: Fired when the user starts talking or the agent starts answering.
- OnTurnEnded: Fired when the user stops talking or the agent finishes its answer.
- OnBargeIn: Fired when the user interrupts the agent.
- OnTranscript: Fired with the text of what the user and the agent say.
- OnAudioOutput: Fired with every chunk of audio of the agent.
- OnToolCall: Fired when the model calls a tool.
- OnRawMessage: Fired with every JSON message received from the provider.

### Guides

- Voice assistant with tools: OnToolCall and MCP tools.
- Barge-in and turn detection: VAD modes, push to talk and interruptions.
- Telephony with G.711: connect the agent to a phone call.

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

## Method details

### Start

Connects to the provider and starts the conversation.

```pascal
procedure Start;
```

```cpp
void __fastcall Start();
```

**Remarks**

Builds the session configuration (instructions, voice, turn detection, transcription, audio format and tools, including the tools of MCPClient), connects with the selected Provider and Transport and, when `Audio.UseDevice` is True, opens the microphone and the speaker. Calling it on an active session does nothing.

Raises an exception when the connection fails or when vatWebRTC is selected with Gemini. A device that can not be opened does not raise: OnError reports it and SendAudio keeps working.

**Example**

```pascal
oVoice.OpenAIOptions.ApiKey := 'API_KEY';
Try
  oVoice.Start;
Except
  On E: Exception do
    Memo1.Lines.Add('Start failed: ' + E.Message);
End;
```

```cpp
oVoice->OpenAIOptions->ApiKey = "API_KEY";
try
{
  oVoice->Start();
}
catch (Exception &E)
{
  Memo1->Lines->Add("Start failed: " + E.Message);
}
```

### Stop

Closes the session and releases the audio device.

```pascal
procedure Stop;
```

```cpp
void __fastcall Stop();
```

**Remarks**

Stops the microphone and the speaker, closes the connection and raises OnDisconnect. It can be called from inside an event handler of the component.

**Example**

```pascal
oVoice.Stop;
```

```cpp
oVoice->Stop();
```

### SendAudio

Sends user audio when the application captures it itself.

```pascal
procedure SendAudio(const aData: TBytes);
```

```cpp
void __fastcall SendAudio(const System::DynamicArray<System::Byte> aData);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aData` | `const TBytes` | Audio in the format of `Audio.Format`: PCM16 mono at `Audio.SampleRate`, or G.711 at 8000 Hz. |

**Remarks**

Use it when `Audio.UseDevice` is False, on platforms without a device (Linux, macOS), for telephony, or to stream a file. The audio is converted to the format of the provider and, when TurnDetection.Mode is vtdClientVAD, it also feeds the local voice activity detection. Send small chunks (20 to 100 ms) at the speed they are produced.

Raises an exception when the session is not active.

**Example**

```pascal
oVoice.Audio.UseDevice := False;
oVoice.Audio.Format := vafPCM16;
oVoice.Audio.SampleRate := 16000;
oVoice.Start;

// ... 20 ms of PCM16 mono at 16 kHz = 640 bytes
SetLength(vChunk, 640);
FillChar(vChunk[0], Length(vChunk), 0);
oVoice.SendAudio(vChunk);
```

```cpp
oVoice->Audio->UseDevice = false;
oVoice->Audio->Format = vafPCM16;
oVoice->Audio->SampleRate = 16000;
oVoice->Start();

// ... 20 ms of PCM16 mono at 16 kHz = 640 bytes
TBytes vChunk;
vChunk.Length = 640;
memset(&vChunk[0], 0, vChunk.Length);
oVoice->SendAudio(vChunk);
```

### SendText

Sends a text message as a user turn.

```pascal
procedure SendText(const aText: string);
```

```cpp
void __fastcall SendText(const UnicodeString aText);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aText` | `const string` | Text of the user message. |

**Remarks**

Adds a user message to the conversation and the agent answers it with voice, as if it had been spoken. Useful for a typed fallback or to give context during the call. Raises an exception when the session is not active.

**Example**

```pascal
oVoice.SendText('What time is it in Tokyo?');
```

```cpp
oVoice->SendText("What time is it in Tokyo?");
```

### Interrupt

Stops the current answer of the agent (manual barge-in).

```pascal
procedure Interrupt;
```

```cpp
void __fastcall Interrupt();
```

**Remarks**

Does the same as an automatic barge-in: clears the pending playback, cancels the answer, truncates the agent message at the audio that was heard, and raises OnBargeIn and OnTurnEnded. It works even when BargeIn is False, and does nothing when the agent is not speaking.

**Example**

```pascal
procedure TForm1.btnStopTalkingClick(Sender: TObject);
begin
  oVoice.Interrupt;
end;
```

```cpp
void __fastcall TForm1::btnStopTalkingClick(TObject *Sender)
{
  oVoice->Interrupt();
}
```

### CommitAudio

Ends the user turn with the audio sent so far.

```pascal
procedure CommitAudio;
```

```cpp
void __fastcall CommitAudio();
```

**Remarks**

Used with TurnDetection.Mode set to `vtdManual`: the audio sent since the last commit becomes the user message. Call CreateResponse next to get the answer. With the other modes the turns are committed automatically. Raises an exception when the session is not active.

**Example**

```pascal
// ... push to talk: the application decides where the user turn ends
oVoice.TurnDetection.Mode := vtdManual;
oVoice.Start;

// ... when the user releases the talk button
oVoice.CommitAudio;
oVoice.CreateResponse;
```

```cpp
// ... push to talk: the application decides where the user turn ends
oVoice->TurnDetection->Mode = vtdManual;
oVoice->Start();

// ... when the user releases the talk button
oVoice->CommitAudio();
oVoice->CreateResponse();
```

### CreateResponse

Asks the agent to answer now.

```pascal
procedure CreateResponse;
```

```cpp
void __fastcall CreateResponse();
```

**Remarks**

Asks the provider for an answer to the conversation so far. Needed after CommitAudio in manual mode, or when TurnDetection.CreateResponse is False. Tool results and SendText already create the answer. Raises an exception when the session is not active.

**Example**

```pascal
oVoice.CommitAudio;
oVoice.CreateResponse;
```

```cpp
oVoice->CommitAudio();
oVoice->CreateResponse();
```

