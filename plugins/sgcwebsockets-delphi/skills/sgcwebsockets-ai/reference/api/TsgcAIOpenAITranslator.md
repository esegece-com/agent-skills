# TsgcAIOpenAITranslator

unit: sgcAI
Edition: Enterprise

Add `sgcAI` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `TextToSpeech: TsgcTextToSpeech` | [TsgcTextToSpeech](../types/TsgcTextToSpeech.md) | `__property TsgcTextToSpeech * TextToSpeech;` | Optional text-to-speech component that speaks aloud the translation returned by the OpenAI API. |
| `AudioRecorder: TsgcAudioRecorder` | [TsgcAudioRecorder](../types/TsgcAudioRecorder.md) | `__property TsgcAudioRecorder * AudioRecorder;` | Assigns the audio recorder that captures microphone input before it is sent to the OpenAI transcriptions endpoint. |
| `OpenAIOptions: TsgcHTTPOpenAI_Options` | [TsgcHTTPOpenAI_Options](../types/TsgcHTTPOpenAI_Options.md) | `__property TsgcHTTPOpenAI_Options * OpenAIOptions;` | Configures the OpenAI account credentials and logging used to reach the transcriptions and Chat Completion endpoints. |
| `TranslatorOptions: TsgcHTTPOpenAITranslator_Options` | [TsgcHTTPOpenAITranslator_Options](../types/TsgcHTTPOpenAITranslator_Options.md) | `__property TsgcHTTPOpenAITranslator_Options * TranslatorOptions;` | Groups the translation settings: the model that transcribes the captured audio, the chat model that translates the text and the target language. |
| `TLSOptions: TsgcHTTPTLS_Options` | [TsgcHTTPTLS_Options](../types/TsgcHTTPTLS_Options.md) | `__property TsgcHTTPTLS_Options * TLSOptions;` |  |
| `Version: String (read-only)` | `String` | `__property UnicodeString Version /* read-only */;` | Returns the current version string of the sgcWebSockets library. |
| `SpeechToText: TsgcSpeechToText` | [TsgcSpeechToText](../types/TsgcSpeechToText.md) | `__property TsgcSpeechToText * SpeechToText;` |  |

## Events

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `OnAudioStart: TsgcOpenAIAudioStart` | [TsgcOpenAIAudioStart](../types/TsgcOpenAIAudioStart.md) | `__property TsgcOpenAIAudioStart OnAudioStart;` | Fires as soon as the assigned audio recorder begins capturing microphone input. |
| `OnAudioStop: TsgcOpenAIAudioStop` | [TsgcOpenAIAudioStop](../types/TsgcOpenAIAudioStop.md) | `__property TsgcOpenAIAudioStop OnAudioStop;` | Fires when the audio recorder has finished capturing, right before the file is sent to the OpenAI transcriptions endpoint. |
| `OnTranslation: TsgcOpenAITranslation` | [TsgcOpenAITranslation](../types/TsgcOpenAITranslation.md) | `__property TsgcOpenAITranslation OnTranslation;` | Fires when OpenAI returns the translated text; lets the application inspect, edit, or discard the translation. |

## Methods

Delphi

```pascal
procedure Start;
procedure Stop;
```

C++Builder

```cpp
void __fastcall Start();
void __fastcall Stop();
```

| Methods | Description |
| --- | --- |
| `Start` | Starts capturing audio from the assigned recorder so the user can speak the phrase to translate. |
| `Stop` | Stops the audio recorder and triggers the translation of the captured audio through OpenAI (transcription plus chat translation). |

