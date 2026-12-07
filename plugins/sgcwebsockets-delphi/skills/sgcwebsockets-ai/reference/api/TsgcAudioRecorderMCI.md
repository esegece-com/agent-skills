# TsgcAudioRecorderMCI

unit: sgcAI
Edition: Enterprise

Add `sgcAI` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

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

