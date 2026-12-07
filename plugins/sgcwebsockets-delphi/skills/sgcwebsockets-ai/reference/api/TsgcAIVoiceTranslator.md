# TsgcAIVoiceTranslator

unit: sgcAI_VoiceTranslator
Edition: Enterprise

Add `sgcAI_VoiceTranslator` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

Realtime speech to speech translation with the OpenAI realtime translation API: speak in any language and hear the translation while you talk.

TsgcAIVoiceTranslator streams the microphone to the OpenAI realtime translation API (`wss://api.openai.com/v1/realtime/translations`, model `gpt-realtime-translate`) and plays the translated speech on the speakers as it arrives. It also delivers the transcript of what the speaker says and the translated text. There is no turn taking and no recording step: the translation runs continuously while the session is open.

It is built on the same audio and WebSocket infrastructure as TsgcAIVoiceAgent. Use it instead of the `/v1/audio/translations` endpoint and the `whisper-1` model, which OpenAI removes on 2027-02-26. To translate a recorded file into text and speak it with a text to speech component, use TsgcAIOpenAITranslator.

### How It Works

- Start opens the WebSocket connection with the ApiKey, waits for the session, sends the target Language and opens the microphone and the speakers.
- The microphone audio is streamed continuously as PCM16 mono at 24 kHz, silence included.
- The translated audio is played on the speakers and delivered in OnOutputAudio. The source text arrives in OnInputTranscript and the translated text in OnOutputTranscript.
- The target language can be changed while the session runs with SetLanguage.
- Stop asks OpenAI to flush the pending translation, waits until the session is closed and releases the audio device.

### Supported Platforms

| **Platform** | **Microphone and speaker** | **Notes** |
| --- | --- | --- |
| Windows | Yes (waveIn / waveOut) |  |
| Android | Yes | The application must request the RECORD_AUDIO permission at runtime before Start. |
| iOS | Yes | Add NSMicrophoneUsageDescription to the Info.plist of the application. |
| Linux, macOS | No | Set AudioCapture and AudioPlayback to False and exchange the audio with SendAudio and OnOutputAudio. |

### Quick Start

```pascal
uses
  sgcAI_VoiceTranslator;

oTranslator := TsgcAIVoiceTranslator.Create(nil);
oTranslator.ApiKey := 'API_KEY';
oTranslator.Language := 'es';
oTranslator.OnInputTranscript := oTranslatorInputTranscript;
oTranslator.OnOutputTranscript := oTranslatorOutputTranscript;
oTranslator.OnError := oTranslatorError;
oTranslator.Start;
```

```pascal
procedure TForm1.oTranslatorOutputTranscript(Sender: TObject;
  const aDelta: string);
begin
  Memo1.Text := Memo1.Text + aDelta;
end;

procedure TForm1.oTranslatorError(Sender: TObject; const aError: string);
begin
  Memo1.Lines.Add('Error: ' + aError);
end;
```

**Events**

- OnSessionCreated: Fired when OpenAI has created the translation session.
- OnInputTranscript: Fired with the text of what the speaker says, in the original language.
- OnOutputTranscript: Fired with the translated text.
- OnOutputAudio: Fired with every chunk of translated audio.
- OnSessionClosed: Fired when OpenAI has closed the session.
- OnError: Fired when OpenAI, the connection or the audio device reports an error.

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

## Method details

### Start

Connects to OpenAI and starts translating.

```pascal
procedure Start;
```

```cpp
void __fastcall Start();
```

**Remarks**

Opens the WebSocket connection to BaseURL with the Model, waits for the `session.created` event (up to 10 seconds), sends the target Language and opens the microphone and the speakers (AudioCapture, AudioPlayback). From then on the microphone audio is streamed continuously, silence included, and the translation arrives in the events.

Raises an exception when the connection can not be opened or the session is not created. If the audio device can not be opened, OnError is raised and the session keeps running, so the audio can still be sent with SendAudio. Calling Start when the session is already active does nothing.

**Example**

```pascal
oTranslator.ApiKey := 'API_KEY';
oTranslator.Language := 'de';
try
  oTranslator.Start;
except
  on E: Exception do
    Memo1.Lines.Add(E.Message);
end;
```

### Stop

Ends the session and releases the audio device.

```pascal
procedure Stop;
```

```cpp
void __fastcall Stop();
```

**Remarks**

Stops the microphone, sends `session.close` so OpenAI flushes the audio already sent, waits for `session.closed` (up to 10 seconds, raising OnSessionClosed) and closes the connection. It can be called from inside an event handler of the component: the session is then released from a helper thread.

**Example**

```pascal
oTranslator.Stop;
```

### SendAudio

Sends audio when the application captures it itself.

```pascal
procedure SendAudio(const aPCM16: TBytes);
```

```cpp
void __fastcall SendAudio(const System::DynamicArray<System::Byte> aPCM16);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aPCM16` | `const TBytes` | Audio as PCM16 mono at 24000 Hz, little endian. |

**Remarks**

Use it when AudioCapture is False, on platforms without an audio device (Linux, macOS), or to translate a file or a stream. The audio is sent as a `session.input_audio_buffer.append` message. Send small chunks at the speed they are produced and keep sending while nobody talks: the service expects a continuous stream, silence included.

Raises the exception `Voice translator is not active.` when the session is not running.

**Example**

```pascal
oTranslator.AudioCapture := False;
oTranslator.Start;

// ... 20 ms of PCM16 mono at 24 kHz = 960 bytes
SetLength(vChunk, 960);
FillChar(vChunk[0], Length(vChunk), 0);
oTranslator.SendAudio(vChunk);
```

### SetLanguage

Changes the target language, also while the session runs.

```pascal
procedure SetLanguage(const aLanguage: string);
```

```cpp
void __fastcall SetLanguage(const UnicodeString aLanguage);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aLanguage` | `const string` | Language code of the translation, for example `es`. |

**Remarks**

It is the setter of Language. When the session is running, a `session.update` message with the new language is sent at once and the following translation uses it. Before Start, it only stores the value.

**Example**

```pascal
oTranslator.SetLanguage('it');
```

