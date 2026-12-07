# TsgcAudioRecorderMCI

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets
delphi unit: sgcAI

Add `using esegece.sgcWebSockets;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Overview

This component is used to capture the microphone audio and store it in a wave file.

This component is used to capture the microphone audio and store it in a wave file. Currently only Windows is supported.

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `TsgcAudioRecorderMCI_Options MCIOptions { get; set; }` | [TsgcAudioRecorderMCI_Options](../types/TsgcAudioRecorderMCI_Options.md) | MCI-specific tuning for automatic audio-level detection. |
| `TsgcAudioRecorderOptions RecorderOptions { get; set; }` | [TsgcAudioRecorderOptions](../types/TsgcAudioRecorderOptions.md) | General recorder settings: output filename and capture mode. |

## Events

| Event | Handler | Description |
| --- | --- | --- |
| `OnAudio` | `EventHandler` | |
| `OnStart` | `EventHandler` | |
| `OnStop` | `EventHandler` | |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `void Dispose()` | `void` | |
| `void Start()` | `void` | Starts capturing microphone audio to the configured wave file. |
| `void Stop()` | `void` | Stops capture and saves the recorded audio to disk. |

## Method details

### Start

Starts capturing microphone audio to the configured wave file.

```csharp
void Start();
```

**Remarks**

Opens a new MCI `waveaudio` device (alias `sgcRec`) plus a second device used to sample the input level, configures the capture format (16-bit, mono, 22050 Hz) and issues the MCI `record` command. The `OnStart` event is fired when capture begins. When `RecorderOptions.Mode` is `camoAuto`, an internal timer monitors the input level and automatically invokes `Stop` once silence longer than `MCIOptions.StopAfter` seconds is detected. In `camoManual` mode the caller is responsible for calling `Stop`. Only Windows is supported.

### Stop

Stops capture and saves the recorded audio to disk.

```csharp
void Stop();
```

**Remarks**

Terminates the level-monitoring timer, sends the MCI `stop` and `save` commands to flush the captured audio to `RecorderOptions.FileName`, and closes the `sgcRec` device. The `OnStop` event is raised once capture has ended, and the `OnAudio` event is fired when the wave file is ready for processing (after a successful save in `camoManual` mode or at the end of an automatic session in `camoAuto` mode). Safe to call even if the automatic mode has already stopped the capture internally.

