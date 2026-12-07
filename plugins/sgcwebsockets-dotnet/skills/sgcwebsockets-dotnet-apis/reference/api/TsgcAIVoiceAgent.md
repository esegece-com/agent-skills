# TsgcAIVoiceAgent

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets
delphi unit: sgcAI_VoiceAgent

Add `using esegece.sgcWebSockets;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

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

```csharp
using esegece.sgcWebSockets;

TsgcAIVoiceAgent voice = new TsgcAIVoiceAgent();
voice.Provider = TsgcAIVoiceAgentProvider.vapOpenAI;
voice.OpenAIOptions.ApiKey = "API_KEY";
voice.OpenAIOptions.Voice = "alloy";
voice.Instructions = "You are a friendly assistant. Answer briefly.";
voice.OnTranscript += OnVoiceTranscript;
voice.OnError += (sender, error) => Console.WriteLine("Error: " + error);
voice.Start();
```

```csharp
void OnVoiceTranscript(object sender, TsgcAIVoiceAgentRole aRole,
  string aText, bool aFinal)
{
  if (aFinal)
  {
    if (aRole == TsgcAIVoiceAgentRole.varUser)
      Console.WriteLine("You: " + aText);
    else
      Console.WriteLine("Agent: " + aText);
  }
}
```

### Guides

- Voice assistant with tools: OnToolCall and MCP tools.
- Barge-in and turn detection: VAD modes, push to talk and interruptions.
- Telephony with G.711: connect the agent to a phone call.

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `bool Active { get; set; }` | `bool` | Starts or stops the voice session. |
| `TsgcAIVoiceAgent_Audio_Options Audio { get; set; }` | [TsgcAIVoiceAgent_Audio_Options](../types/TsgcAIVoiceAgent_Audio_Options.md) | Audio format of SendAudio and OnAudioOutput, and use of the local microphone and speaker. |
| `bool BargeIn { get; set; }` | `bool` | Stops the agent as soon as the user starts talking. |
| `TsgcAIVoiceAgent_Gemini_Options GeminiOptions { get; set; }` | [TsgcAIVoiceAgent_Gemini_Options](../types/TsgcAIVoiceAgent_Gemini_Options.md) | Credentials, model and voice used when Provider is vapGemini. |
| `string Instructions { get; set; }` | `string` | System instructions of the agent: role, language, tone and rules. |
| `TsgcWSAPI_Client_MCP MCPClient { get; set; }` | [TsgcWSAPI_Client_MCP](../types/TsgcWSAPI_Client_MCP.md) | MCP client whose tools the agent can call. |
| `TwsNotifyEvent NotifyEvents { get; set; }` | [TwsNotifyEvent](../types/TwsNotifyEvent.md) | Thread in which the events are raised. |
| `TsgcAIVoiceAgent_OpenAI_Options OpenAIOptions { get; set; }` | [TsgcAIVoiceAgent_OpenAI_Options](../types/TsgcAIVoiceAgent_OpenAI_Options.md) | Credentials, model and voice used when Provider is vapOpenAI. |
| `TsgcAIVoiceAgentProvider Provider { get; set; }` | [TsgcAIVoiceAgentProvider](../types/TsgcAIVoiceAgentProvider.md) | AI provider of the realtime session: OpenAI Realtime or Gemini Live. |
| `TsgcAIVoiceAgentTools Tools { get; set; }` | [TsgcAIVoiceAgentTools](../types/TsgcAIVoiceAgentTools.md) | Functions the agent can call, handled in OnToolCall. |
| `TsgcAIVoiceAgent_Transcription_Options Transcription { get; set; }` | [TsgcAIVoiceAgent_Transcription_Options](../types/TsgcAIVoiceAgent_Transcription_Options.md) | Transcription of the user speech and of the agent answers. |
| `TsgcAIVoiceAgentTransport Transport { get; set; }` | [TsgcAIVoiceAgentTransport](../types/TsgcAIVoiceAgentTransport.md) | Connection used to reach the provider: WebSocket or WebRTC. |
| `TsgcAIVoiceAgent_TurnDetection_Options TurnDetection { get; set; }` | [TsgcAIVoiceAgent_TurnDetection_Options](../types/TsgcAIVoiceAgent_TurnDetection_Options.md) | How the end of a user turn is detected: server VAD, semantic VAD, client VAD or manual. |

## Events

| Event | Handler | Description |
| --- | --- | --- |
| `OnAudioOutput` | [TsgcAIVoiceAgentAudioEvent](../types/TsgcAIVoiceAgentAudioEvent.md) | Fired with every chunk of audio of the agent. |
| `OnBargeIn` | `EventHandler` | Fired when the user interrupts the agent. |
| `OnConnect` | `EventHandler` | Fired when the connection with the provider is open. |
| `OnDisconnect` | `EventHandler` | Fired when the session is closed. |
| `OnError` | [TsgcAIVoiceAgentErrorEvent](../types/TsgcAIVoiceAgentErrorEvent.md) | Fired when the provider, the transport, the audio device or a tool reports an error. |
| `OnRawMessage` | [TsgcAIVoiceAgentSessionTextEvent](../types/TsgcAIVoiceAgentSessionTextEvent.md) | Fired with every JSON message received from the provider. |
| `OnSessionCreated` | [TsgcAIVoiceAgentSessionEvent](../types/TsgcAIVoiceAgentSessionEvent.md) | Fired when the provider has created the session. |
| `OnToolCall` | [TsgcAIVoiceAgentToolCallEvent](../types/TsgcAIVoiceAgentToolCallEvent.md) | Fired when the model calls a tool. |
| `OnTranscript` | [TsgcAIVoiceAgentTranscriptEvent](../types/TsgcAIVoiceAgentTranscriptEvent.md) | Fired with the text of what the user and the agent say. |
| `OnTurnEnded` | [TsgcAIVoiceAgentTurnEndEvent](../types/TsgcAIVoiceAgentTurnEndEvent.md) | Fired when the user stops talking or the agent finishes its answer. |
| `OnTurnStarted` | [TsgcAIVoiceAgentTurnEvent](../types/TsgcAIVoiceAgentTurnEvent.md) | Fired when the user starts talking or the agent starts answering. |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `void CommitAudio()` | `void` | Ends the user turn with the audio sent so far. |
| `void CreateResponse()` | `void` | Asks the agent to answer now. |
| `void Dispose()` | `void` | |
| `void Interrupt()` | `void` | Stops the current answer of the agent (manual barge-in). |
| `void SendAudio(byte[] aData)` | `void` | Sends user audio when the application captures it itself. |
| `void SendText(string aText)` | `void` | Sends a text message as a user turn. |
| `void Start()` | `void` | Connects to the provider and starts the conversation. |
| `void Stop()` | `void` | Closes the session and releases the audio device. |

## Method details

### CommitAudio

Ends the user turn with the audio sent so far.

```csharp
void CommitAudio();
```

**Remarks**

Used with TurnDetection.Mode set to `vtdManual`: the audio sent since the last commit becomes the user message. Call CreateResponse next to get the answer. With the other modes the turns are committed automatically. Raises an exception when the session is not active.

**Example**

```csharp
// ... push to talk: the application decides where the user turn ends
voice.TurnDetection.Mode = TsgcAIVoiceAgentTurnDetectionMode.vtdManual;
voice.Start();

// ... when the user releases the talk button
voice.CommitAudio();
voice.CreateResponse();
```

### CreateResponse

Asks the agent to answer now.

```csharp
void CreateResponse();
```

**Remarks**

Asks the provider for an answer to the conversation so far. Needed after CommitAudio in manual mode, or when TurnDetection.CreateResponse is False. Tool results and SendText already create the answer. Raises an exception when the session is not active.

**Example**

```csharp
voice.CommitAudio();
voice.CreateResponse();
```

### Interrupt

Stops the current answer of the agent (manual barge-in).

```csharp
void Interrupt();
```

**Remarks**

Does the same as an automatic barge-in: clears the pending playback, cancels the answer, truncates the agent message at the audio that was heard, and raises OnBargeIn and OnTurnEnded. It works even when BargeIn is False, and does nothing when the agent is not speaking.

**Example**

```csharp
void btnStopTalking_Click(object sender, EventArgs e)
{
  voice.Interrupt();
}
```

### SendAudio

Sends user audio when the application captures it itself.

```csharp
void SendAudio(byte[] aData);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aData` | `byte[]` | Audio in the format of `Audio.Format`: PCM16 mono at `Audio.SampleRate`, or G.711 at 8000 Hz. |

**Remarks**

Use it when `Audio.UseDevice` is False, on platforms without a device (Linux, macOS), for telephony, or to stream a file. The audio is converted to the format of the provider and, when TurnDetection.Mode is vtdClientVAD, it also feeds the local voice activity detection. Send small chunks (20 to 100 ms) at the speed they are produced.

Raises an exception when the session is not active.

**Example**

```csharp
voice.Audio.UseDevice = false;
voice.Audio.Format = TsgcAIVoiceAgentAudioFormat.vafPCM16;
voice.Audio.SampleRate = 16000;
voice.Start();

// ... 20 ms of PCM16 mono at 16 kHz = 640 bytes
byte[] chunk = new byte[640];
voice.SendAudio(chunk);
```

### SendText

Sends a text message as a user turn.

```csharp
void SendText(string aText);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aText` | `string` | Text of the user message. |

**Remarks**

Adds a user message to the conversation and the agent answers it with voice, as if it had been spoken. Useful for a typed fallback or to give context during the call. Raises an exception when the session is not active.

**Example**

```csharp
voice.SendText("What time is it in Tokyo?");
```

### Start

Connects to the provider and starts the conversation.

```csharp
void Start();
```

**Remarks**

Builds the session configuration (instructions, voice, turn detection, transcription, audio format and tools, including the tools of MCPClient), connects with the selected Provider and Transport and, when `Audio.UseDevice` is True, opens the microphone and the speaker. Calling it on an active session does nothing.

Raises an exception when the connection fails or when vatWebRTC is selected with Gemini. A device that can not be opened does not raise: OnError reports it and SendAudio keeps working.

**Example**

```csharp
voice.OpenAIOptions.ApiKey = "API_KEY";
try
{
  voice.Start();
}
catch (Exception e)
{
  Console.WriteLine("Start failed: " + e.Message);
}
```

### Stop

Closes the session and releases the audio device.

```csharp
void Stop();
```

**Remarks**

Stops the microphone and the speaker, closes the connection and raises OnDisconnect. It can be called from inside an event handler of the component.

**Example**

```csharp
voice.Stop();
```

