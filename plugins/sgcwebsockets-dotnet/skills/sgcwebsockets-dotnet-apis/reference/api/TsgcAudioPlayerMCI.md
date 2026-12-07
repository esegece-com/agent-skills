# TsgcAudioPlayerMCI

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets
delphi unit: sgcAI

Add `using esegece.sgcWebSockets;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Overview

This component is used to play the mp3 files received from the text-to-speech providers.

This component is used to play the mp3 files received from the text-to-speech providers. Currently only Windows is supported.

## Events

| Event | Handler | Description |
| --- | --- | --- |
| `OnStart` | `EventHandler` | |
| `OnStop` | `EventHandler` | |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `void Dispose()` | `void` | |
| `void Play(string aFileName)` | `void` | Plays the specified audio file (wav or mp3) through MCI. |

## Method details

### Play

Plays the specified audio file (wav or mp3) through MCI.

```csharp
void Play(string aFileName);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aFileName` | `string` | Full path to the audio file to play. Supported formats include wav and mp3. |

**Remarks**

Opens the file through the Windows Media Control Interface (MCI) and starts playback asynchronously. Internally the component issues an MCI `open` followed by a `play ... notify` command, so control returns immediately to the caller. The `OnStart` event is raised when playback begins, and `OnStop` is raised when the MCI device signals that playback has finished. Only Windows is supported.

