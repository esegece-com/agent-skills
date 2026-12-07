# TsgcAIOpenAIEmbeddings

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets
delphi unit: sgcAI

Add `using esegece.sgcWebSockets;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `TsgcAI_Database_Vector Database { get; set; }` | [TsgcAI_Database_Vector](../types/TsgcAI_Database_Vector.md) |
| `TsgcOpenAI_Embeddings_Options EmbeddingsOptions { get; set; }` | [TsgcOpenAI_Embeddings_Options](../types/TsgcOpenAI_Embeddings_Options.md) |
| `TsgcHTTPOpenAI_Options OpenAIOptions { get; set; }` | [TsgcHTTPOpenAI_Options](../types/TsgcHTTPOpenAI_Options.md) |

## Events

| Event | Handler |
| --- | --- |
| `OnAfterCreateEmbedding` | [TsgcOpenAIAfterCreateEmbedding](../types/TsgcOpenAIAfterCreateEmbedding.md) |
| `OnBeforeCreateEmbedding` | [TsgcOpenAIBeforeCreateEmbedding](../types/TsgcOpenAIBeforeCreateEmbedding.md) |
| `OnCreateEmbeddingsProgress` | [TsgcOpenAICreateEmbeddingsProgress](../types/TsgcOpenAICreateEmbeddingsProgress.md) |
| `OnCreateEmbeddingsStart` | [TsgcOpenAICreateEmbeddingsStart](../types/TsgcOpenAICreateEmbeddingsStart.md) |
| `OnCreateEmbeddingsStop` | [TsgcOpenAICreateEmbeddingsStop](../types/TsgcOpenAICreateEmbeddingsStop.md) |

## Methods

| Method | Returns |
| --- | --- |
| `void CreateEmbeddings(string aInput)` | `void` |
| `void CreateEmbeddingsFromFile(string aFileName)` | `void` |
| `void Dispose()` | `void` |
| `string GetEmbedding(string aInput, string aParams)` | `string` |

