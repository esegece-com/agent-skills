# TsgcAIOCR_Base

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

## Properties

| Property | Type |
| --- | --- |
| `string Language { get; set; }` | `string` |

## Events

| Event | Handler |
| --- | --- |
| `OnOCRText` | [TsgcAIOCRTextEvent](TsgcAIOCRTextEvent.md) |

## Methods

| Method | Returns |
| --- | --- |
| `string RecognizeFile(string aFileName)` | `string` |
| `string RecognizeStream(Stream aStream, string aExtension)` | `string` |

