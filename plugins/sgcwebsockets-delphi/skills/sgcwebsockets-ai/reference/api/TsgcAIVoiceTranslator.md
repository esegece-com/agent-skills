# TsgcAIVoiceTranslator

unit: sgcAI_VoiceTranslator
Edition: Enterprise

Add `sgcAI_VoiceTranslator` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `Active: Boolean` | `Boolean` | `__property bool Active;` | Starts or stops the translation session. |
| `ApiKey: string` | `string` | `__property UnicodeString ApiKey;` | OpenAI API key used to open the translation session. |
| `Model: string` | `string` | `__property UnicodeString Model;` | OpenAI model of the realtime translation session. |
| `Language: string` | `string` | `__property UnicodeString Language;` | Language of the translated audio and text. |
| `SafetyIdentifier: string` | `string` | `__property UnicodeString SafetyIdentifier;` | Hashed identifier of the end user, sent to OpenAI. |
| `BaseURL: string` | `string` | `__property UnicodeString BaseURL;` | WebSocket endpoint of the OpenAI realtime translation API. |
| `AudioCapture: Boolean` | `Boolean` | `__property bool AudioCapture;` | Captures the microphone and streams it to OpenAI. |
| `AudioPlayback: Boolean` | `Boolean` | `__property bool AudioPlayback;` | Plays the translated audio on the speakers. |
| `NotifyEvents: TwsNotifyEvent` | [TwsNotifyEvent](../types/TwsNotifyEvent.md) | `__property TwsNotifyEvent NotifyEvents;` | Thread in which the events are raised. |
| `Version: String (read-only)` | `String` | `__property UnicodeString Version /* read-only */;` | Read-only component version string. |

## Events

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `OnSessionCreated: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnSessionCreated;` | Fired when OpenAI has created the translation session. |
| `OnInputTranscript: TsgcAIVoiceTranslatorTextEvent` | [TsgcAIVoiceTranslatorTextEvent](../types/TsgcAIVoiceTranslatorTextEvent.md) | `__property TsgcAIVoiceTranslatorTextEvent OnInputTranscript;` | Fired with the text of what the speaker says, in the original language. |
| `OnOutputTranscript: TsgcAIVoiceTranslatorTextEvent` | [TsgcAIVoiceTranslatorTextEvent](../types/TsgcAIVoiceTranslatorTextEvent.md) | `__property TsgcAIVoiceTranslatorTextEvent OnOutputTranscript;` | Fired with the translated text. |
| `OnOutputAudio: TsgcAIVoiceTranslatorAudioEvent` | [TsgcAIVoiceTranslatorAudioEvent](../types/TsgcAIVoiceTranslatorAudioEvent.md) | `__property TsgcAIVoiceTranslatorAudioEvent OnOutputAudio;` | Fired with every chunk of translated audio. |
| `OnSessionClosed: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnSessionClosed;` | Fired when OpenAI has closed the session. |
| `OnError: TsgcAIVoiceAgentErrorEvent` | [TsgcAIVoiceAgentErrorEvent](../types/TsgcAIVoiceAgentErrorEvent.md) | `__property TsgcAIVoiceAgentErrorEvent OnError;` | Fired when OpenAI, the connection or the audio device reports an error. |

## Methods

Delphi

```pascal
procedure Start;
procedure Stop;
procedure SendAudio(const aPCM16: TBytes);
procedure SetLanguage(const aLanguage: string);
```

C++Builder

```cpp
void __fastcall Start();
void __fastcall Stop();
void __fastcall SendAudio(const System::DynamicArray<System::Byte> aPCM16);
void __fastcall SetLanguage(const UnicodeString aLanguage);
```

| Methods | Description |
| --- | --- |
| `Start` | Connects to OpenAI and starts translating. |
| `Stop` | Ends the session and releases the audio device. |
| `SendAudio` | Sends audio when the application captures it itself. |
| `SetLanguage` | Changes the target language, also while the session runs. |

