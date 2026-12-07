# TsgcTextToSpeechSystem

unit: sgcAI
Edition: Enterprise

Add `sgcAI` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

This is the default Text-To-Speech provided by the Operating System, currently only Windows is supported.

This is the default Text-To-Speech provided by the Operating System, currently only Windows is supported.

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `Version: String (read-only)` | `String` | `__property UnicodeString Version /* read-only */;` | Read-only string with the sgcWebSockets library version. |
| `AudioPlayer: TsgcAudioPlayer` | [TsgcAudioPlayer](../types/TsgcAudioPlayer.md) | `__property TsgcAudioPlayer * AudioPlayer;` |  |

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
| `TextToSpeech` | Speaks the supplied text using the Windows SAPI voice engine (SpVoice) via OLE automation. |

## Method details

### TextToSpeech

Speaks the supplied text using the Windows SAPI voice engine (SpVoice) via OLE automation.

```pascal
procedure TextToSpeech(const aText: string);
```

```cpp
void __fastcall TextToSpeech(const UnicodeString aText);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aText` | `const string` | Text to be spoken through the default Windows SAPI voice. |

**Remarks**

Creates a `SAPI.SpVoice` OLE object and calls its `Speak` method to output the text through the system's default voice and audio device. No API keys or network access are required. `OnStart` is fired before playback begins and `OnStop` when it ends. Available on Windows only.

**Example**

```pascal
oTTS := TsgcTextToSpeech_System.Create(nil);
try
  oTTS.TextToSpeech('Hello from Windows SAPI.');
finally
  oTTS.Free;
end;
```

