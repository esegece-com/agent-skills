# TsgcAIVoiceTranslator

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets
delphi unit: sgcAI_VoiceTranslator

Add `using esegece.sgcWebSockets;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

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

In the .NET port the microphone and the speaker are available on Windows only. On other platforms set AudioCapture and AudioPlayback to false and exchange the audio with SendAudio and OnOutputAudio.

### Quick Start

```csharp
using esegece.sgcWebSockets;

TsgcAIVoiceTranslator translator = new TsgcAIVoiceTranslator();
translator.ApiKey = "API_KEY";
translator.Language = "es";
translator.OnInputTranscript += OnTranslatorInputTranscript;
translator.OnOutputTranscript += OnTranslatorOutputTranscript;
translator.OnError += (sender, error) => Console.WriteLine("Error: " + error);
translator.Start();
```

```csharp
void OnTranslatorOutputTranscript(object sender, string aDelta)
{
  Console.Write(aDelta);
}
```

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `bool Active { get; set; }` | `bool` | Starts or stops the translation session. |
| `string ApiKey { get; set; }` | `string` | OpenAI API key used to open the translation session. |
| `bool AudioCapture { get; set; }` | `bool` | Captures the microphone and streams it to OpenAI. |
| `bool AudioPlayback { get; set; }` | `bool` | Plays the translated audio on the speakers. |
| `string BaseURL { get; set; }` | `string` | WebSocket endpoint of the OpenAI realtime translation API. |
| `string Language { get; set; }` | `string` | Language of the translated audio and text. |
| `string Model { get; set; }` | `string` | OpenAI model of the realtime translation session. |
| `TwsNotifyEvent NotifyEvents { get; set; }` | [TwsNotifyEvent](../types/TwsNotifyEvent.md) | Thread in which the events are raised. |
| `string SafetyIdentifier { get; set; }` | `string` | Hashed identifier of the end user, sent to OpenAI. |

## Events

| Event | Handler | Description |
| --- | --- | --- |
| `OnError` | [TsgcAIVoiceAgentErrorEvent](../types/TsgcAIVoiceAgentErrorEvent.md) | Fired when OpenAI, the connection or the audio device reports an error. |
| `OnInputTranscript` | [TsgcAIVoiceTranslatorTextEvent](../types/TsgcAIVoiceTranslatorTextEvent.md) | Fired with the text of what the speaker says, in the original language. |
| `OnOutputAudio` | [TsgcAIVoiceTranslatorAudioEvent](../types/TsgcAIVoiceTranslatorAudioEvent.md) | Fired with every chunk of translated audio. |
| `OnOutputTranscript` | [TsgcAIVoiceTranslatorTextEvent](../types/TsgcAIVoiceTranslatorTextEvent.md) | Fired with the translated text. |
| `OnSessionClosed` | `EventHandler` | Fired when OpenAI has closed the session. |
| `OnSessionCreated` | `EventHandler` | Fired when OpenAI has created the translation session. |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `void Dispose()` | `void` | |
| `void SendAudio(byte[] aPCM16)` | `void` | Sends audio when the application captures it itself. |
| `void SetLanguage(string aLanguage)` | `void` | Changes the target language, also while the session runs. |
| `void Start()` | `void` | Connects to OpenAI and starts translating. |
| `void Stop()` | `void` | Ends the session and releases the audio device. |

## Method details

### SendAudio

Sends audio when the application captures it itself.

```csharp
void SendAudio(byte[] aPCM16);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aPCM16` | `byte[]` | Audio as PCM16 mono at 24000 Hz, little endian. |

**Remarks**

Use it when AudioCapture is False, on platforms without an audio device (Linux, macOS), or to translate a file or a stream. The audio is sent as a `session.input_audio_buffer.append` message. Send small chunks at the speed they are produced and keep sending while nobody talks: the service expects a continuous stream, silence included.

Raises the exception `Voice translator is not active.` when the session is not running.

**Example**

```csharp
translator.AudioCapture = false;
translator.Start();

// ... 20 ms of PCM16 mono at 24 kHz = 960 bytes
byte[] chunk = new byte[960];
translator.SendAudio(chunk);
```

### SetLanguage

Changes the target language, also while the session runs.

```csharp
void SetLanguage(string aLanguage);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aLanguage` | `string` | Language code of the translation, for example `es`. |

**Remarks**

It is the setter of Language. When the session is running, a `session.update` message with the new language is sent at once and the following translation uses it. Before Start, it only stores the value.

**Example**

```csharp
translator.SetLanguage("it");
```

### Start

Connects to OpenAI and starts translating.

```csharp
void Start();
```

**Remarks**

Opens the WebSocket connection to BaseURL with the Model, waits for the `session.created` event (up to 10 seconds), sends the target Language and opens the microphone and the speakers (AudioCapture, AudioPlayback). From then on the microphone audio is streamed continuously, silence included, and the translation arrives in the events.

Raises an exception when the connection can not be opened or the session is not created. If the audio device can not be opened, OnError is raised and the session keeps running, so the audio can still be sent with SendAudio. Calling Start when the session is already active does nothing.

**Example**

```csharp
translator.ApiKey = "API_KEY";
translator.Language = "de";
try
{
  translator.Start();
}
catch (Exception e)
{
  Console.WriteLine(e.Message);
}
```

### Stop

Ends the session and releases the audio device.

```csharp
void Stop();
```

**Remarks**

Stops the microphone, sends `session.close` so OpenAI flushes the audio already sent, waits for `session.closed` (up to 10 seconds, raising OnSessionClosed) and closes the connection. It can be called from inside an event handler of the component: the session is then released from a helper thread.

**Example**

```csharp
translator.Stop();
```

