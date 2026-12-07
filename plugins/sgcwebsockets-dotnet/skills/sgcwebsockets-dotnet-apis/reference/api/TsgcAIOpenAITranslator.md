# TsgcAIOpenAITranslator

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets
delphi unit: sgcAI

Add `using esegece.sgcWebSockets;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Overview

Records the microphone, transcribes the speech, translates the text into the selected language with OpenAI and speaks the translation.

To build a Translator with voice commands, the component does the following steps:

1. The microphone audio must be captured, so a speech-to-text system is needed to get the text that will be sent to OpenAI.
   1. Capturing the microphone audio is done using the component TsgcAudioRecorderMCI.
   2. Once the audio is captured, it is sent to the OpenAI transcriptions endpoint (`/v1/audio/transcriptions`) with the model `gpt-transcribe`, which returns the text in the language that was spoken.
2. The transcript is sent to OpenAI using the ChatCompletion API (model `gpt-6-luna` by default), which translates it into the target language (`English` by default). The translated text is delivered in the OnTranslation event. The models and the language are set in TranslatorOptions.
3. The translation is then converted to speech using one of the following components:
   1. TsgcTextToSpeechSystem: (currently only for Windows) uses the Windows text-to-speech from the operating system.
   2. TsgcTextToSpeechGoogle: sends the response from OpenAI to the Google Cloud Servers and an mp3 file is returned which is played by the TsgcAudioPlayerMCI.
   3. TsgcTextToSpeechAmazon: sends the response from OpenAI to the Amazon AWS Servers and an mp3 file is returned which is played by the TsgcAudioPlayerMCI.

Earlier versions sent the audio to the whisper-1 model of the translations endpoint (`/v1/audio/translations`), which only translates into English. OpenAI removes that endpoint and whisper-1 on 2027-02-26. The component no longer uses them, and with the default settings the result is the same English translation. For live speech to speech translation, without recording a file first, use TsgcAIVoiceTranslator.

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `TsgcAudioRecorder AudioRecorder { get; set; }` | [TsgcAudioRecorder](../types/TsgcAudioRecorder.md) | Assigns the audio recorder that captures microphone input before it is sent to the OpenAI transcriptions endpoint. |
| `TsgcHTTPOpenAI_Options OpenAIOptions { get; set; }` | [TsgcHTTPOpenAI_Options](../types/TsgcHTTPOpenAI_Options.md) | Configures the OpenAI account credentials and logging used to reach the transcriptions and Chat Completion endpoints. |
| `TsgcSpeechToText SpeechToText { get; set; }` | [TsgcSpeechToText](../types/TsgcSpeechToText.md) | |
| `TsgcTextToSpeech TextToSpeech { get; set; }` | [TsgcTextToSpeech](../types/TsgcTextToSpeech.md) | Optional text-to-speech component that speaks aloud the translation returned by the OpenAI API. |
| `TsgcHTTPOpenAITranslator_Options TranslatorOptions { get; set; }` | [TsgcHTTPOpenAITranslator_Options](../types/TsgcHTTPOpenAITranslator_Options.md) | Groups the translation settings: the model that transcribes the captured audio, the chat model that translates the text and the target language. |

## Events

| Event | Handler | Description |
| --- | --- | --- |
| `OnAudioStart` | [TsgcOpenAIAudioStart](../types/TsgcOpenAIAudioStart.md) | Fires as soon as the assigned audio recorder begins capturing microphone input. |
| `OnAudioStop` | [TsgcOpenAIAudioStop](../types/TsgcOpenAIAudioStop.md) | Fires when the audio recorder has finished capturing, right before the file is sent to the OpenAI transcriptions endpoint. |
| `OnTranslation` | [TsgcOpenAITranslation](../types/TsgcOpenAITranslation.md) | Fires when OpenAI returns the translated text; lets the application inspect, edit, or discard the translation. |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `void Dispose()` | `void` | |
| `void Start()` | `void` | Starts capturing audio from the assigned recorder so the user can speak the phrase to translate. |
| `void Stop()` | `void` | Stops the audio recorder and triggers the translation of the captured audio through OpenAI (transcription plus chat translation). |

## Method details

### Start

Starts capturing audio from the assigned recorder so the user can speak the phrase to translate.

```csharp
void Start();
```

**Remarks**

Invokes `AudioRecorder.Start` and fires `OnAudioStart` as soon as the recorder begins capturing. The `AudioRecorder` property must be assigned before calling `Start`; otherwise an access violation is raised. After the recorder stops, the translator automatically uploads the recorded file to the OpenAI transcriptions endpoint, translates the transcript with a chat model, and, if a `TextToSpeech` component is assigned and the returned text is not empty, plays the translation back. When the recorder is configured with `RecorderOptions.Mode = camoAuto`, `Start` is also invoked internally after the text-to-speech playback finishes, allowing a continuous voice conversation loop.

### Stop

Stops the audio recorder and triggers the translation of the captured audio through OpenAI (transcription plus chat translation).

```csharp
void Stop();
```

**Remarks**

Invokes `AudioRecorder.Stop` to finalize the audio file. The recorder's stop notification fires `OnAudioStop` and then, inside the translator pipeline, the captured file is transcribed by the OpenAI transcriptions endpoint using the model specified by `TranslatorOptions.Translation.Model`. When the API returns the translation, `OnTranslation` fires with the translated text and a variable `Accept` flag; if `Accept` remains `True` and a `TextToSpeech` component is assigned, the text is spoken aloud. Calling `Stop` without a prior `Start` is safe: the assigned recorder simply ignores the request.

