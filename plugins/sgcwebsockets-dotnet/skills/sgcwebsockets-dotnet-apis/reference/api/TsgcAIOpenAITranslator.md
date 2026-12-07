# TsgcAIOpenAITranslator

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets
delphi unit: sgcAI

Add `using esegece.sgcWebSockets;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `TsgcAudioRecorder AudioRecorder { get; set; }` | [TsgcAudioRecorder](../types/TsgcAudioRecorder.md) |
| `TsgcHTTPOpenAI_Options OpenAIOptions { get; set; }` | [TsgcHTTPOpenAI_Options](../types/TsgcHTTPOpenAI_Options.md) |
| `TsgcSpeechToText SpeechToText { get; set; }` | [TsgcSpeechToText](../types/TsgcSpeechToText.md) |
| `TsgcTextToSpeech TextToSpeech { get; set; }` | [TsgcTextToSpeech](../types/TsgcTextToSpeech.md) |
| `TsgcHTTPOpenAITranslator_Options TranslatorOptions { get; set; }` | [TsgcHTTPOpenAITranslator_Options](../types/TsgcHTTPOpenAITranslator_Options.md) |

## Events

| Event | Handler |
| --- | --- |
| `OnAudioStart` | [TsgcOpenAIAudioStart](../types/TsgcOpenAIAudioStart.md) |
| `OnAudioStop` | [TsgcOpenAIAudioStop](../types/TsgcOpenAIAudioStop.md) |
| `OnTranslation` | [TsgcOpenAITranslation](../types/TsgcOpenAITranslation.md) |

## Methods

| Method | Returns |
| --- | --- |
| `void Dispose()` | `void` |
| `void Start()` | `void` |
| `void Stop()` | `void` |

