# TsgcAIOpenAIChatBot

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets
delphi unit: sgcAI

Add `using esegece.sgcWebSockets;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `TsgcAudioRecorder AudioRecorder { get; set; }` | [TsgcAudioRecorder](../types/TsgcAudioRecorder.md) |
| `TsgcHTTPOpenAIChatBot_Options ChatBotOptions { get; set; }` | [TsgcHTTPOpenAIChatBot_Options](../types/TsgcHTTPOpenAIChatBot_Options.md) |
| `TsgcAI_OpenAI_Embeddings Embeddings { get; set; }` | [TsgcAI_OpenAI_Embeddings](../types/TsgcAI_OpenAI_Embeddings.md) |
| `TsgcHTTPOpenAI_Options OpenAIOptions { get; set; }` | [TsgcHTTPOpenAI_Options](../types/TsgcHTTPOpenAI_Options.md) |
| `TsgcSpeechToText SpeechToText { get; set; }` | [TsgcSpeechToText](../types/TsgcSpeechToText.md) |
| `TsgcTextToSpeech TextToSpeech { get; set; }` | [TsgcTextToSpeech](../types/TsgcTextToSpeech.md) |

## Events

| Event | Handler |
| --- | --- |
| `OnAudioStart` | [TsgcOpenAIAudioStart](../types/TsgcOpenAIAudioStart.md) |
| `OnAudioStop` | [TsgcOpenAIAudioStop](../types/TsgcOpenAIAudioStop.md) |
| `OnChatCompletion` | [TsgcOpenAIChatCompletion](../types/TsgcOpenAIChatCompletion.md) |
| `OnTranscription` | [TsgcOpenAITranscription](../types/TsgcOpenAITranscription.md) |

## Methods

| Method | Returns |
| --- | --- |
| `void ChatAsSystem(string aText, bool aTextToSpeech, TsgcOpenAIClass_Request_Completion_Message[] aHistory)` | `void` |
| `void ChatAsUser(string aPrompt, TsgcOpenAIClass_Request_Completion_Message[] aHistory)` | `void` |
| `void Dispose()` | `void` |
| `string GetEmbedding(string aPrompt, string aParams)` | `string` |
| `void Start()` | `void` |
| `void Stop()` | `void` |

