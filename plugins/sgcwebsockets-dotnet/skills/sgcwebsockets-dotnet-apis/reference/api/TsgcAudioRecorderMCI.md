# TsgcAudioRecorderMCI

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets
delphi unit: sgcAI

Add `using esegece.sgcWebSockets;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `TsgcAudioRecorderMCI_Options MCIOptions { get; set; }` | [TsgcAudioRecorderMCI_Options](../types/TsgcAudioRecorderMCI_Options.md) |
| `TsgcAudioRecorderOptions RecorderOptions { get; set; }` | [TsgcAudioRecorderOptions](../types/TsgcAudioRecorderOptions.md) |

## Events

| Event | Handler |
| --- | --- |
| `OnAudio` | `EventHandler` |
| `OnStart` | `EventHandler` |
| `OnStop` | `EventHandler` |

## Methods

| Method | Returns |
| --- | --- |
| `void Dispose()` | `void` |
| `void Start()` | `void` |
| `void Stop()` | `void` |

