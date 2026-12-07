# TsgcTextToSpeechGoogle

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets
delphi unit: sgcAI

Add `using esegece.sgcWebSockets;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `TsgcAudioPlayer AudioPlayer { get; set; }` | [TsgcAudioPlayer](../types/TsgcAudioPlayer.md) |
| `TsgcTextToSpeechGoogleOptions GoogleOptions { get; set; }` | [TsgcTextToSpeechGoogleOptions](../types/TsgcTextToSpeechGoogleOptions.md) |

## Events

| Event | Handler |
| --- | --- |
| `OnStart` | `EventHandler` |
| `OnStop` | `EventHandler` |

## Methods

| Method | Returns |
| --- | --- |
| `void Dispose()` | `void` |
| `void TextToSpeech(string aText)` | `void` |

