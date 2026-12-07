# TsgcAudioRecorderMCI

unit: sgcAI
Edition: Enterprise

Add `sgcAI` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

This component is used to capture the microphone audio and store it in a wave file.

This component is used to capture the microphone audio and store it in a wave file. Currently only Windows is supported.

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `MCIOptions: TsgcAudioRecorderMCI_Options` | [TsgcAudioRecorderMCI_Options](../types/TsgcAudioRecorderMCI_Options.md) | `__property TsgcAudioRecorderMCI_Options * MCIOptions;` | MCI-specific tuning for automatic audio-level detection. |
| `RecorderOptions: TsgcAudioRecorderOptions` | [TsgcAudioRecorderOptions](../types/TsgcAudioRecorderOptions.md) | `__property TsgcAudioRecorderOptions * RecorderOptions;` | General recorder settings: output filename and capture mode. |
| `Version: String (read-only)` | `String` | `__property UnicodeString Version /* read-only */;` | Returns the current version string of the sgcWebSockets library. |

## Events

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `OnAudio: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnAudio;` |
| `OnStart: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnStart;` |
| `OnStop: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnStop;` |

## Methods

Delphi

```pascal
procedure Start;
procedure Stop;
```

C++Builder

```cpp
void __fastcall Start();
void __fastcall Stop();
```

| Methods | Description |
| --- | --- |
| `Start` | Starts capturing microphone audio to the configured wave file. |
| `Stop` | Stops capture and saves the recorded audio to disk. |

## Method details

### Start

Starts capturing microphone audio to the configured wave file.

```pascal
procedure Start;
```

```cpp
void __fastcall Start();
```

**Remarks**

Opens a new MCI `waveaudio` device (alias `sgcRec`) plus a second device used to sample the input level, configures the capture format (16-bit, mono, 22050 Hz) and issues the MCI `record` command. The `OnStart` event is fired when capture begins. When `RecorderOptions.Mode` is `camoAuto`, an internal timer monitors the input level and automatically invokes `Stop` once silence longer than `MCIOptions.StopAfter` seconds is detected. In `camoManual` mode the caller is responsible for calling `Stop`. Only Windows is supported.

**Example**

```pascal
sgcAudioRecorderMCI1.RecorderOptions.FileName := 'C:\audio\capture.wav';
sgcAudioRecorderMCI1.RecorderOptions.Mode := camoManual;
sgcAudioRecorderMCI1.Start;
```

### Stop

Stops capture and saves the recorded audio to disk.

```pascal
procedure Stop;
```

```cpp
void __fastcall Stop();
```

**Remarks**

Terminates the level-monitoring timer, sends the MCI `stop` and `save` commands to flush the captured audio to `RecorderOptions.FileName`, and closes the `sgcRec` device. The `OnStop` event is raised once capture has ended, and the `OnAudio` event is fired when the wave file is ready for processing (after a successful save in `camoManual` mode or at the end of an automatic session in `camoAuto` mode). Safe to call even if the automatic mode has already stopped the capture internally.

**Example**

```pascal
sgcAudioRecorderMCI1.Stop;
```

