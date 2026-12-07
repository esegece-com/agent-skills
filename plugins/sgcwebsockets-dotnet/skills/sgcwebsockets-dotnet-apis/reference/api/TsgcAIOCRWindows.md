# TsgcAIOCRWindows

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets
delphi unit: sgcAI

Add `using esegece.sgcWebSockets;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `string Language { get; set; }` | `string` |
| `int TimeoutMs { get; set; }` | `int` |

## Events

| Event | Handler |
| --- | --- |
| `OnOCRText` | [TsgcAIOCRTextEvent](../types/TsgcAIOCRTextEvent.md) |

## Methods

| Method | Returns |
| --- | --- |
| `void GetAvailableLanguages(IList<string> aList)` | `void` |
| `bool IsAvailable()` | `bool` |
| `string RecognizeFile(string aFileName)` | `string` |
| `string RecognizeStream(Stream aStream, string aExtension)` | `string` |

