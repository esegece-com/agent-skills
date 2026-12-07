# TsgcAIDatabaseVectorFile

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets
delphi unit: sgcAI

Add `using esegece.sgcWebSockets;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `TsgcDBVectorFileOptions VectorFileOptions { get; set; }` | [TsgcDBVectorFileOptions](../types/TsgcDBVectorFileOptions.md) |

## Events

| Event | Handler |
| --- | --- |
| `OnBeginAddData` | [TsgcAIOnBeginAddData](../types/TsgcAIOnBeginAddData.md) |

## Methods

| Method | Returns |
| --- | --- |
| `void AddData(string aInput, string aVector)` | `void` |
| `void BeginAddData()` | `void` |
| `void EndAddData()` | `void` |
| `string QueryData(string aVector)` | `string` |

