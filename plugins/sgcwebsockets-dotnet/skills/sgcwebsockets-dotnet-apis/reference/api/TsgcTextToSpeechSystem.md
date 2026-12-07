# TsgcTextToSpeechSystem

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets
delphi unit: sgcAI

Add `using esegece.sgcWebSockets;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Overview

This is the default Text-To-Speech provided by the Operating System, currently only Windows is supported.

This is the default Text-To-Speech provided by the Operating System, currently only Windows is supported.

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `TsgcAudioPlayer AudioPlayer { get; set; }` | [TsgcAudioPlayer](../types/TsgcAudioPlayer.md) | |

## Events

| Event | Handler | Description |
| --- | --- | --- |
| `OnStart` | `EventHandler` | |
| `OnStop` | `EventHandler` | |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `void TextToSpeech(string aText)` | `void` | Speaks the supplied text using the Windows SAPI voice engine (SpVoice) via OLE automation. |

## Method details

### TextToSpeech

Speaks the supplied text using the Windows SAPI voice engine (SpVoice) via OLE automation.

```csharp
void TextToSpeech(string aText);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aText` | `string` | Text to be spoken through the default Windows SAPI voice. |

**Remarks**

Creates a `SAPI.SpVoice` OLE object and calls its `Speak` method to output the text through the system's default voice and audio device. No API keys or network access are required. `OnStart` is fired before playback begins and `OnStop` when it ends. Available on Windows only.

