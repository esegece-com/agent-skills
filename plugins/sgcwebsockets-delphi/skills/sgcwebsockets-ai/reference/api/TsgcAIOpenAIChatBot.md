# TsgcAIOpenAIChatBot

unit: sgcAI
Edition: Enterprise

Add `sgcAI` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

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

