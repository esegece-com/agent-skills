# TsgcTextToSpeechAmazon

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets
delphi unit: sgcAI

Add `using esegece.sgcWebSockets;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Overview

Text-To-Speech is an API provided by Amazon AWS that allows you to convert text to mp3 files.

Text-To-Speech is an API provided by Amazon AWS that allows you to convert text to mp3 files. It requires an Amazon AWS account and setting up the Polly API.

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `TsgcTextToSpeechAmazonOptions AmazonOptions { get; set; }` | [TsgcTextToSpeechAmazonOptions](../types/TsgcTextToSpeechAmazonOptions.md) | Amazon Polly configuration: AWS credentials, audio output format and voice selection. |
| `TsgcAudioPlayer AudioPlayer { get; set; }` | [TsgcAudioPlayer](../types/TsgcAudioPlayer.md) | Optional TsgcAudioPlayer used to play back the audio file returned by Amazon Polly. |

## Events

| Event | Handler | Description |
| --- | --- | --- |
| `OnStart` | `EventHandler` | |
| `OnStop` | `EventHandler` | |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `void TextToSpeech(string aText)` | `void` | Sends the text to Amazon Polly and stores the synthesized audio in AmazonOptions.FileName. |

## Method details

### TextToSpeech

Sends the text to Amazon Polly and stores the synthesized audio in AmazonOptions.FileName.

```csharp
void TextToSpeech(string aText);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aText` | `string` | Text to be converted to speech. Interpreted as plain text or SSML depending on `AmazonOptions.TextType`. |

**Remarks**

Builds a Polly `synthesize` request using the values configured in `AmazonOptions`, signs it with the AWS credentials, writes the returned audio to `AmazonOptions.FileName` and - if an `AudioPlayer` is assigned - plays the file. The generated file is deleted after playback so that each call starts from a clean state.

