# TsgcAIVoiceTranslator

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets
delphi unit: sgcAI_VoiceTranslator

Add `using esegece.sgcWebSockets;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `bool Active { get; set; }` | `bool` |
| `string ApiKey { get; set; }` | `string` |
| `bool AudioCapture { get; set; }` | `bool` |
| `bool AudioPlayback { get; set; }` | `bool` |
| `string BaseURL { get; set; }` | `string` |
| `string Language { get; set; }` | `string` |
| `string Model { get; set; }` | `string` |
| `TwsNotifyEvent NotifyEvents { get; set; }` | [TwsNotifyEvent](../types/TwsNotifyEvent.md) |
| `string SafetyIdentifier { get; set; }` | `string` |

## Events

| Event | Handler |
| --- | --- |
| `OnError` | [TsgcAIVoiceAgentErrorEvent](../types/TsgcAIVoiceAgentErrorEvent.md) |
| `OnInputTranscript` | [TsgcAIVoiceTranslatorTextEvent](../types/TsgcAIVoiceTranslatorTextEvent.md) |
| `OnOutputAudio` | [TsgcAIVoiceTranslatorAudioEvent](../types/TsgcAIVoiceTranslatorAudioEvent.md) |
| `OnOutputTranscript` | [TsgcAIVoiceTranslatorTextEvent](../types/TsgcAIVoiceTranslatorTextEvent.md) |
| `OnSessionClosed` | `EventHandler` |
| `OnSessionCreated` | `EventHandler` |

## Methods

| Method | Returns |
| --- | --- |
| `void Dispose()` | `void` |
| `void SendAudio(byte[] aPCM16)` | `void` |
| `void SetLanguage(string aLanguage)` | `void` |
| `void Start()` | `void` |
| `void Stop()` | `void` |

