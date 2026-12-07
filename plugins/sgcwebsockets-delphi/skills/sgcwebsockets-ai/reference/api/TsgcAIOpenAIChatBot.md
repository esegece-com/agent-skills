# TsgcAIOpenAIChatBot

unit: sgcAI
Edition: Enterprise

Add `sgcAI` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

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

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `TextToSpeech: TsgcTextToSpeech` | [TsgcTextToSpeech](../types/TsgcTextToSpeech.md) | `__property TsgcTextToSpeech * TextToSpeech;` | Component used to speak the assistant reply (System, Google or Amazon TTS). |
| `AudioRecorder: TsgcAudioRecorder` | [TsgcAudioRecorder](../types/TsgcAudioRecorder.md) | `__property TsgcAudioRecorder * AudioRecorder;` | Component used to capture microphone audio that is sent to Whisper for transcription. |
| `Embeddings: TsgcAI_OpenAI_Embeddings` | [TsgcAI_OpenAI_Embeddings](../types/TsgcAI_OpenAI_Embeddings.md) | `__property TsgcAI_OpenAI_Embeddings * Embeddings;` | Optional embeddings store used to retrieve context (RAG) before a chat completion. |
| `OpenAIOptions: TsgcHTTPOpenAI_Options` | [TsgcHTTPOpenAI_Options](../types/TsgcHTTPOpenAI_Options.md) | `__property TsgcHTTPOpenAI_Options * OpenAIOptions;` | OpenAI API credentials and logging (ApiKey, Organization, LogOptions) shared by Whisper, ChatCompletion and Embeddings calls. |
| `ChatBotOptions: TsgcHTTPOpenAIChatBot_Options` | [TsgcHTTPOpenAIChatBot_Options](../types/TsgcHTTPOpenAIChatBot_Options.md) | `__property TsgcHTTPOpenAIChatBot_Options * ChatBotOptions;` | ChatBot behaviour: Transcription (Whisper model/language) and ChatCompletion (model, Enabled flag). |
| `TLSOptions: TsgcHTTPTLS_Options` | [TsgcHTTPTLS_Options](../types/TsgcHTTPTLS_Options.md) | `__property TsgcHTTPTLS_Options * TLSOptions;` |  |
| `Version: String (read-only)` | `String` | `__property UnicodeString Version /* read-only */;` | Read-only sgcWebSockets library version string. |
| `SpeechToText: TsgcSpeechToText` | [TsgcSpeechToText](../types/TsgcSpeechToText.md) | `__property TsgcSpeechToText * SpeechToText;` |  |

## Events

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `OnAudioStart: TsgcOpenAIAudioStart` | [TsgcOpenAIAudioStart](../types/TsgcOpenAIAudioStart.md) | `__property TsgcOpenAIAudioStart OnAudioStart;` | Fires when the AudioRecorder begins capturing microphone audio. |
| `OnAudioStop: TsgcOpenAIAudioStop` | [TsgcOpenAIAudioStop](../types/TsgcOpenAIAudioStop.md) | `__property TsgcOpenAIAudioStop OnAudioStop;` | Fires after microphone capture stops and before transcription is sent to Whisper. |
| `OnChatCompletion: TsgcOpenAIChatCompletion` | [TsgcOpenAIChatCompletion](../types/TsgcOpenAIChatCompletion.md) | `__property TsgcOpenAIChatCompletion OnChatCompletion;` | Fires when the OpenAI ChatCompletion API returns an assistant reply; exposes Role and Content. |
| `OnTranscription: TsgcOpenAITranscription` | [TsgcOpenAITranscription](../types/TsgcOpenAITranscription.md) | `__property TsgcOpenAITranscription OnTranscription;` | Fires when Whisper returns the speech-to-text result; lets you edit the text or reject it. |
| `OnError: TsgcOpenAIChatBotError` | [TsgcOpenAIChatBotError](../types/TsgcOpenAIChatBotError.md) | `__property TsgcOpenAIChatBotError OnError;` | Fires when the transcription or ChatCompletion request fails; exposes the error message. |

## Methods

Delphi

```pascal
procedure ChatAsUser(const aPrompt: string; aHistory: TsgcOpenAIArray_Request_Completion_Messages = nil);
procedure ChatAsSystem(const aText: string; aTextToSpeech: Boolean = False; aHistory: TsgcOpenAIArray_Request_Completion_Messages = nil);
function GetEmbedding(const aPrompt: string; const aParams: string = ''): string;
procedure Start;
procedure Stop;
```

C++Builder

```cpp
void __fastcall ChatAsUser(const UnicodeString aPrompt, TsgcOpenAIArray_Request_Completion_Messages * aHistory = nil);
void __fastcall ChatAsSystem(const UnicodeString aText, bool aTextToSpeech = False, TsgcOpenAIArray_Request_Completion_Messages * aHistory = nil);
UnicodeString __fastcall GetEmbedding(const UnicodeString aPrompt, const UnicodeString aParams = '');
void __fastcall Start();
void __fastcall Stop();
```

| Methods | Description |
| --- | --- |
| `ChatAsUser` | Sends a text prompt as the user role and triggers a ChatCompletion reply (spoken via TextToSpeech). |
| `ChatAsSystem` | Sends a system-role instruction to steer the assistant; speech output is off by default. |
| `Start` | Starts microphone recording through the attached AudioRecorder. |
| `Stop` | Stops recording; the captured audio is then sent to Whisper for transcription. |

## Method details

### ChatAsUser

Sends a text prompt as the user role and triggers a ChatCompletion reply (spoken via TextToSpeech).

```pascal
procedure ChatAsUser(const aPrompt: string; aHistory: TsgcOpenAIArray_Request_Completion_Messages = nil);
```

```cpp
void __fastcall ChatAsUser(const UnicodeString aPrompt, TsgcOpenAIArray_Request_Completion_Messages * aHistory = nil);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aPrompt` | `const string` | The user message sent to the ChatCompletion API. |
| `aHistory` | `TsgcOpenAIArray_Request_Completion_Messages` | Optional previous messages prepended to the request to preserve conversation context. Pass `nil` for a single-turn call. |

**Remarks**

Builds a ChatCompletion request using `ChatBotOptions.ChatCompletion.Model`, appends `aHistory` (if any) followed by the new user message, and calls the OpenAI API. The assistant reply is raised via `OnChatCompletion` and then forwarded to `TextToSpeech` (speech is always on for this method).

**Example**

```pascal
sgcChatBot.ChatAsUser('What time is it in Tokyo?');
```

### ChatAsSystem

Sends a system-role instruction to steer the assistant; speech output is off by default.

```pascal
procedure ChatAsSystem(const aText: string; aTextToSpeech: Boolean = False; aHistory: TsgcOpenAIArray_Request_Completion_Messages = nil);
```

```cpp
void __fastcall ChatAsSystem(const UnicodeString aText, bool aTextToSpeech = False, TsgcOpenAIArray_Request_Completion_Messages * aHistory = nil);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aText` | `const string` | The system-role instruction that conditions the assistant (for example persona, tone, or RAG context). |
| `aTextToSpeech` | `Boolean` | When `True`, the assistant reply is also spoken through `TextToSpeech`. Defaults to `False`. |
| `aHistory` | `TsgcOpenAIArray_Request_Completion_Messages` | Optional earlier messages that should precede the system instruction. Pass `nil` to start fresh. |

**Remarks**

Use this method to inject persona or retrieval context before the next user turn. Because no user prompt is sent, `aTextToSpeech` defaults to `False` — the assistant would just acknowledge the instruction. Combine `ChatAsSystem` with a follow-up `ChatAsUser` to implement a RAG workflow.

**Example**

```pascal
sgcChatBot.ChatAsSystem('You are a concise technical-support agent.');
sgcChatBot.ChatAsUser('My camera shows a black screen. What do I try first?');
```

### Start

Starts microphone recording through the attached AudioRecorder.

```pascal
procedure Start;
```

```cpp
void __fastcall Start();
```

**Remarks**

Delegates to `AudioRecorder.Start` and raises `OnAudioStart` once capture begins. Requires a non-nil `AudioRecorder`. When `AudioRecorder.RecorderOptions.Mode = camoAuto`, the ChatBot calls `Start` automatically after each TextToSpeech playback to create a continuous voice loop.

**Example**

```pascal
sgcChatBot.Start;
// ... user speaks into the microphone ...
sgcChatBot.Stop;
```

### Stop

Stops recording; the captured audio is then sent to Whisper for transcription.

```pascal
procedure Stop;
```

```cpp
void __fastcall Stop();
```

**Remarks**

Delegates to `AudioRecorder.Stop` and raises `OnAudioStop`. The recorded file at `AudioRecorder.RecorderOptions.Filename` is then uploaded to the Whisper endpoint; the resulting text is delivered through `OnTranscription`, and — if `ChatBotOptions.ChatCompletion.Enabled` is `True` — forwarded to the ChatCompletion API. The local audio file is deleted after transcription.

**Example**

```pascal
sgcChatBot.Stop; // triggers Whisper + ChatCompletion + TextToSpeech
```

