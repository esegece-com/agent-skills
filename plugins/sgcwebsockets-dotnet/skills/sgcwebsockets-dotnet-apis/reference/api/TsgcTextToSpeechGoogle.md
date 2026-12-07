# TsgcTextToSpeechGoogle

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets
delphi unit: sgcAI

Add `using esegece.sgcWebSockets;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Overview

Text-To-Speech is an API provided by Google Cloud that allows you to convert text to mp3 files.

Text-To-Speech is an API provided by Google Cloud that allows you to convert text to mp3 files. It requires a Google Cloud account and setting up the Text-To-Speech account.

Once the Text-To-Speech Account is configured, a JSON settings file must be downloaded and set to the property GoogleOptions.Settings.

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `TsgcAudioPlayer AudioPlayer { get; set; }` | [TsgcAudioPlayer](../types/TsgcAudioPlayer.md) | Optional TsgcAudioPlayer used to play back the audio returned by Google Cloud Text-To-Speech. |
| `TsgcTextToSpeechGoogleOptions GoogleOptions { get; set; }` | [TsgcTextToSpeechGoogleOptions](../types/TsgcTextToSpeechGoogleOptions.md) | Google Cloud Text-To-Speech configuration: service-account settings, voice, language and audio encoding. |

## Events

| Event | Handler | Description |
| --- | --- | --- |
| `OnStart` | `EventHandler` | |
| `OnStop` | `EventHandler` | |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `void Dispose()` | `void` | |
| `void TextToSpeech(string aText)` | `void` | Sends the text to Google Cloud Text-To-Speech and stores the synthesized audio in GoogleOptions.FileName. |

## Method details

### TextToSpeech

Sends the text to Google Cloud Text-To-Speech and stores the synthesized audio in GoogleOptions.FileName.

```csharp
void TextToSpeech(string aText);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aText` | `string` | Text to be synthesized. Sent as the `input.text` field of the Google Cloud request. |

**Remarks**

Builds a Google Cloud `text:synthesize` request using `GoogleOptions`, obtains a Bearer token through the service-account JWT defined by `GoogleOptions.Settings`, base64-decodes the `audioContent` returned by Google into `GoogleOptions.FileName` and - if an `AudioPlayer` is assigned - plays the file. The file is deleted after playback.

