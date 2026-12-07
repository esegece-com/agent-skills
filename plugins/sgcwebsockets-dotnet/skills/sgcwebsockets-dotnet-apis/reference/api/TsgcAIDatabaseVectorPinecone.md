# TsgcAIDatabaseVectorPinecone

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets
delphi unit: sgcAI

Add `using esegece.sgcWebSockets;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `TsgcAIDBVectorPineconeIndex_Options PineconeIndexOptions { get; set; }` | [TsgcAIDBVectorPineconeIndex_Options](../types/TsgcAIDBVectorPineconeIndex_Options.md) |
| `TsgcHTTPPinecone_Options PineconeOptions { get; set; }` | [TsgcHTTPPinecone_Options](../types/TsgcHTTPPinecone_Options.md) |

## Events

| Event | Handler |
| --- | --- |
| `OnBeginAddData` | [TsgcAIOnBeginAddData](../types/TsgcAIOnBeginAddData.md) |

## Methods

| Method | Returns |
| --- | --- |
| `void AddData(string aInput, string aVector)` | `void` |
| `void BeginAddData()` | `void` |
| `void Dispose()` | `void` |
| `void EndAddData()` | `void` |
| `string QueryData(string aVector)` | `string` |

