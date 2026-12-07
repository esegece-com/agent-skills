# TsgcAIOpenAIChatBot

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets
delphi unit: sgcAI

Add `using esegece.sgcWebSockets;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Overview

The microphone audio must be captured, so a speech-to-text system is needed to get the text that will be sent to OpenAI.

To build a ChatBot with voice commands, the following steps are required:

1. The microphone audio must be captured, so a speech-to-text system is needed to get the text that will be sent to OpenAI.
   1. Capturing the microphone audio is done using the component TsgcAudioRecorderMCI.
   2. Once we've captured the audio, it is sent to the OpenAI Whisper API to convert the audio file to text.
2. Once we get the speech-to-text result, we send the text to OpenAI using the ChatCompletion API.
3. The response from OpenAI must then be converted to speech using one of the following components:
   1. TsgcTextToSpeechSystem: (currently only for Windows) uses the Windows text-to-speech from the operating system.
   2. TsgcTextToSpeechGoogle: sends the response from OpenAI to the Google Cloud Servers and an mp3 file is returned which is played by the TsgcAudioPlayerMCI.
   3. TsgcTextToSpeechAmazon: sends the response from OpenAI to the Amazon AWS Servers and an mp3 file is returned which is played by the TsgcAudioPlayerMCI.

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `TsgcAudioRecorder AudioRecorder { get; set; }` | [TsgcAudioRecorder](../types/TsgcAudioRecorder.md) | Component used to capture microphone audio that is sent to Whisper for transcription. |
| `TsgcHTTPOpenAIChatBot_Options ChatBotOptions { get; set; }` | [TsgcHTTPOpenAIChatBot_Options](../types/TsgcHTTPOpenAIChatBot_Options.md) | ChatBot behaviour: Transcription (Whisper model/language) and ChatCompletion (model, Enabled flag). |
| `TsgcAI_OpenAI_Embeddings Embeddings { get; set; }` | [TsgcAI_OpenAI_Embeddings](../types/TsgcAI_OpenAI_Embeddings.md) | Optional embeddings store used to retrieve context (RAG) before a chat completion. |
| `TsgcHTTPOpenAI_Options OpenAIOptions { get; set; }` | [TsgcHTTPOpenAI_Options](../types/TsgcHTTPOpenAI_Options.md) | OpenAI API credentials and logging (ApiKey, Organization, LogOptions) shared by Whisper, ChatCompletion and Embeddings calls. |
| `TsgcSpeechToText SpeechToText { get; set; }` | [TsgcSpeechToText](../types/TsgcSpeechToText.md) | |
| `TsgcTextToSpeech TextToSpeech { get; set; }` | [TsgcTextToSpeech](../types/TsgcTextToSpeech.md) | Component used to speak the assistant reply (System, Google or Amazon TTS). |

## Events

| Event | Handler | Description |
| --- | --- | --- |
| `OnAudioStart` | [TsgcOpenAIAudioStart](../types/TsgcOpenAIAudioStart.md) | Fires when the AudioRecorder begins capturing microphone audio. |
| `OnAudioStop` | [TsgcOpenAIAudioStop](../types/TsgcOpenAIAudioStop.md) | Fires after microphone capture stops and before transcription is sent to Whisper. |
| `OnChatCompletion` | [TsgcOpenAIChatCompletion](../types/TsgcOpenAIChatCompletion.md) | Fires when the OpenAI ChatCompletion API returns an assistant reply; exposes Role and Content. |
| `OnTranscription` | [TsgcOpenAITranscription](../types/TsgcOpenAITranscription.md) | Fires when Whisper returns the speech-to-text result; lets you edit the text or reject it. |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `void ChatAsSystem(string aText, bool aTextToSpeech, TsgcOpenAIClass_Request_Completion_Message[] aHistory)` | `void` | Sends a system-role instruction to steer the assistant; speech output is off by default. |
| `void ChatAsUser(string aPrompt, TsgcOpenAIClass_Request_Completion_Message[] aHistory)` | `void` | Sends a text prompt as the user role and triggers a ChatCompletion reply (spoken via TextToSpeech). |
| `void Dispose()` | `void` | |
| `string GetEmbedding(string aPrompt, string aParams)` | `string` | |
| `void Start()` | `void` | Starts microphone recording through the attached AudioRecorder. |
| `void Stop()` | `void` | Stops recording; the captured audio is then sent to Whisper for transcription. |

## Method details

### ChatAsSystem

Sends a system-role instruction to steer the assistant; speech output is off by default.

```csharp
void ChatAsSystem(string aText, bool aTextToSpeech, TsgcOpenAIClass_Request_Completion_Message[] aHistory);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aText` | `string` | The system-role instruction that conditions the assistant (for example persona, tone, or RAG context). |
| `aTextToSpeech` | `bool` | When `True`, the assistant reply is also spoken through `TextToSpeech`. Defaults to `False`. |
| `aHistory` | `TsgcOpenAIClass_Request_Completion_Message[]` | Optional earlier messages that should precede the system instruction. Pass `nil` to start fresh. |

**Remarks**

Use this method to inject persona or retrieval context before the next user turn. Because no user prompt is sent, `aTextToSpeech` defaults to `False` — the assistant would just acknowledge the instruction. Combine `ChatAsSystem` with a follow-up `ChatAsUser` to implement a RAG workflow.

### ChatAsUser

Sends a text prompt as the user role and triggers a ChatCompletion reply (spoken via TextToSpeech).

```csharp
void ChatAsUser(string aPrompt, TsgcOpenAIClass_Request_Completion_Message[] aHistory);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aPrompt` | `string` | The user message sent to the ChatCompletion API. |
| `aHistory` | `TsgcOpenAIClass_Request_Completion_Message[]` | Optional previous messages prepended to the request to preserve conversation context. Pass `nil` for a single-turn call. |

**Remarks**

Builds a ChatCompletion request using `ChatBotOptions.ChatCompletion.Model`, appends `aHistory` (if any) followed by the new user message, and calls the OpenAI API. The assistant reply is raised via `OnChatCompletion` and then forwarded to `TextToSpeech` (speech is always on for this method).

### Start

Starts microphone recording through the attached AudioRecorder.

```csharp
void Start();
```

**Remarks**

Delegates to `AudioRecorder.Start` and raises `OnAudioStart` once capture begins. Requires a non-nil `AudioRecorder`. When `AudioRecorder.RecorderOptions.Mode = camoAuto`, the ChatBot calls `Start` automatically after each TextToSpeech playback to create a continuous voice loop.

### Stop

Stops recording; the captured audio is then sent to Whisper for transcription.

```csharp
void Stop();
```

**Remarks**

Delegates to `AudioRecorder.Stop` and raises `OnAudioStop`. The recorded file at `AudioRecorder.RecorderOptions.Filename` is then uploaded to the Whisper endpoint; the resulting text is delivered through `OnTranscription`, and — if `ChatBotOptions.ChatCompletion.Enabled` is `True` — forwarded to the ChatCompletion API. The local audio file is deleted after transcription.

