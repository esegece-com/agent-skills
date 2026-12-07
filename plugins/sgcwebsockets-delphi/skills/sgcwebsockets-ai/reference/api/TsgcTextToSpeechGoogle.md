# TsgcTextToSpeechGoogle

unit: sgcAI
Edition: Enterprise

Add `sgcAI` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

Text-To-Speech is an API provided by Google Cloud that allows you to convert text to mp3 files.

Text-To-Speech is an API provided by Google Cloud that allows you to convert text to mp3 files. It requires a Google Cloud account and setting up the Text-To-Speech account.

Once the Text-To-Speech Account is configured, a JSON settings file must be downloaded and set to the property GoogleOptions.Settings.

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `AudioPlayer: TsgcAudioPlayer` | [TsgcAudioPlayer](../types/TsgcAudioPlayer.md) | `__property TsgcAudioPlayer * AudioPlayer;` | Optional TsgcAudioPlayer used to play back the audio returned by Google Cloud Text-To-Speech. |
| `GoogleOptions: TsgcTextToSpeechGoogleOptions` | [TsgcTextToSpeechGoogleOptions](../types/TsgcTextToSpeechGoogleOptions.md) | `__property TsgcTextToSpeechGoogleOptions * GoogleOptions;` | Google Cloud Text-To-Speech configuration: service-account settings, voice, language and audio encoding. |
| `TLSOptions: TsgcHTTPTLS_Options` | [TsgcHTTPTLS_Options](../types/TsgcHTTPTLS_Options.md) | `__property TsgcHTTPTLS_Options * TLSOptions;` |  |
| `Version: String (read-only)` | `String` | `__property UnicodeString Version /* read-only */;` | Read-only string with the sgcWebSockets library version. |

## Events

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `OnStart: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnStart;` |
| `OnStop: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnStop;` |

## Methods

Delphi

```pascal
procedure TextToSpeech(const aText: string);
```

C++Builder

```cpp
void __fastcall TextToSpeech(const UnicodeString aText);
```

| Methods | Description |
| --- | --- |
| `TextToSpeech` | Sends the text to Google Cloud Text-To-Speech and stores the synthesized audio in GoogleOptions.FileName. |

## Method details

### TextToSpeech

Sends the text to Google Cloud Text-To-Speech and stores the synthesized audio in GoogleOptions.FileName.

```pascal
procedure TextToSpeech(const aText: string);
```

```cpp
void __fastcall TextToSpeech(const UnicodeString aText);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aText` | `const string` | Text to be synthesized. Sent as the `input.text` field of the Google Cloud request. |

**Remarks**

Builds a Google Cloud `text:synthesize` request using `GoogleOptions`, obtains a Bearer token through the service-account JWT defined by `GoogleOptions.Settings`, base64-decodes the `audioContent` returned by Google into `GoogleOptions.FileName` and - if an `AudioPlayer` is assigned - plays the file. The file is deleted after playback.

**Example**

```pascal
oTTS.GoogleOptions.VoiceId := 'en-US-Standard-A';
oTTS.GoogleOptions.Language := 'en-US';
oTTS.GoogleOptions.FileName := 'out.mp3';
oTTS.TextToSpeech('The quick brown fox jumps over the lazy dog.');
```

