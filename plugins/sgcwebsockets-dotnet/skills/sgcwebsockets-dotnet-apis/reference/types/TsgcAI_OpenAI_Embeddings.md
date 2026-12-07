# TsgcAI_OpenAI_Embeddings

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

## Properties

| Property | Type |
| --- | --- |
| `TsgcAI_Database_Vector Database { get; set; }` | [TsgcAI_Database_Vector](TsgcAI_Database_Vector.md) |
| `TsgcOpenAI_Embeddings_Options EmbeddingsOptions { get; set; }` | [TsgcOpenAI_Embeddings_Options](TsgcOpenAI_Embeddings_Options.md) |
| `TsgcHTTPOpenAI_Options OpenAIOptions { get; set; }` | [TsgcHTTPOpenAI_Options](TsgcHTTPOpenAI_Options.md) |

## Events

| Event | Handler |
| --- | --- |
| `OnAfterCreateEmbedding` | [TsgcOpenAIAfterCreateEmbedding](TsgcOpenAIAfterCreateEmbedding.md) |
| `OnBeforeCreateEmbedding` | [TsgcOpenAIBeforeCreateEmbedding](TsgcOpenAIBeforeCreateEmbedding.md) |
| `OnCreateEmbeddingsProgress` | [TsgcOpenAICreateEmbeddingsProgress](TsgcOpenAICreateEmbeddingsProgress.md) |
| `OnCreateEmbeddingsStart` | [TsgcOpenAICreateEmbeddingsStart](TsgcOpenAICreateEmbeddingsStart.md) |
| `OnCreateEmbeddingsStop` | [TsgcOpenAICreateEmbeddingsStop](TsgcOpenAICreateEmbeddingsStop.md) |

## Methods

| Method | Returns |
| --- | --- |
| `void CreateEmbeddings(string aInput)` | `void` |
| `void CreateEmbeddingsFromFile(string aFileName)` | `void` |
| `void Dispose()` | `void` |
| `string GetEmbedding(string aInput, string aParams)` | `string` |

