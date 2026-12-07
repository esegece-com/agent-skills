# TsgcTextToSpeechAmazon

unit: sgcAI
Edition: Enterprise

Add `sgcAI` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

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

