# TsgcAudioRecorderWave

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets
delphi unit: sgcAI

Add `using esegece.sgcWebSockets;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `TsgcAudioRecorderWave_Options WaveOptions { get; set; }` | [TsgcAudioRecorderWave_Options](../types/TsgcAudioRecorderWave_Options.md) |

## Events

| Event | Handler |
| --- | --- |
| `OnAudio` | [TsgcOnAudioStreamEvent](../types/TsgcOnAudioStreamEvent.md) |
| `OnStart` | `EventHandler` |
| `OnStop` | `EventHandler` |

## Methods

| Method | Returns |
| --- | --- |
| `void Dispose()` | `void` |
| `void Start()` | `void` |
| `void Stop()` | `void` |

