# TsgcTextToSpeechAmazon

unit: sgcAI
Edition: Enterprise

Add `sgcAI` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

Text-To-Speech is an API provided by Amazon AWS that allows you to convert text to mp3 files.

Text-To-Speech is an API provided by Amazon AWS that allows you to convert text to mp3 files. It requires an Amazon AWS account and setting up the Polly API.

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `AudioPlayer: TsgcAudioPlayer` | [TsgcAudioPlayer](../types/TsgcAudioPlayer.md) | `__property TsgcAudioPlayer * AudioPlayer;` | Optional TsgcAudioPlayer used to play back the audio file returned by Amazon Polly. |
| `AmazonOptions: TsgcTextToSpeechAmazonOptions` | [TsgcTextToSpeechAmazonOptions](../types/TsgcTextToSpeechAmazonOptions.md) | `__property TsgcTextToSpeechAmazonOptions * AmazonOptions;` | Amazon Polly configuration: AWS credentials, audio output format and voice selection. |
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
| `TextToSpeech` | Sends the text to Amazon Polly and stores the synthesized audio in AmazonOptions.FileName. |

## Method details

### TextToSpeech

Sends the text to Amazon Polly and stores the synthesized audio in AmazonOptions.FileName.

```pascal
procedure TextToSpeech(const aText: string);
```

```cpp
void __fastcall TextToSpeech(const UnicodeString aText);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aText` | `const string` | Text to be converted to speech. Interpreted as plain text or SSML depending on `AmazonOptions.TextType`. |

**Remarks**

Builds a Polly `synthesize` request using the values configured in `AmazonOptions`, signs it with the AWS credentials, writes the returned audio to `AmazonOptions.FileName` and - if an `AudioPlayer` is assigned - plays the file. The generated file is deleted after playback so that each call starts from a clean state.

**Example**

```pascal
oTTS.AmazonOptions.VoiceId := 'Joanna';
oTTS.AmazonOptions.FileName := 'out.mp3';
oTTS.TextToSpeech('The quick brown fox jumps over the lazy dog.');
```

