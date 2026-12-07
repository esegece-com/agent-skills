# TsgcAIOCRTesseract

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets
delphi unit: sgcAI

Add `using esegece.sgcWebSockets;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `string ExecutablePath { get; set; }` | `string` |
| `string ExtraArguments { get; set; }` | `string` |
| `string Language { get; set; }` | `string` |
| `int PageSegMode { get; set; }` | `int` |
| `int TimeoutMs { get; set; }` | `int` |

## Events

| Event | Handler |
| --- | --- |
| `OnOCRText` | [TsgcAIOCRTextEvent](../types/TsgcAIOCRTextEvent.md) |

## Methods

| Method | Returns |
| --- | --- |
| `bool IsAvailable()` | `bool` |
| `string RecognizeFile(string aFileName)` | `string` |
| `string RecognizeStream(Stream aStream, string aExtension)` | `string` |

