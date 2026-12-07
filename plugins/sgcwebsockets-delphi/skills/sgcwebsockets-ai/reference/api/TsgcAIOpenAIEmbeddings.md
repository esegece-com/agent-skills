# TsgcAIOpenAIEmbeddings

unit: sgcAI
Edition: Enterprise

Add `sgcAI` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `Database: TsgcAI_Database_Vector` | [TsgcAI_Database_Vector](../types/TsgcAI_Database_Vector.md) | `__property TsgcAI_Database_Vector * Database;` | Vector database component used to persist the generated embeddings. |
| `OpenAIOptions: TsgcHTTPOpenAI_Options` | [TsgcHTTPOpenAI_Options](../types/TsgcHTTPOpenAI_Options.md) | `__property TsgcHTTPOpenAI_Options * OpenAIOptions;` | Connection settings for the OpenAI API (API key, organization, logging and retry). |
| `EmbeddingsOptions: TsgcOpenAI_Embeddings_Options` | [TsgcOpenAI_Embeddings_Options](../types/TsgcOpenAI_Embeddings_Options.md) | `__property TsgcOpenAI_Embeddings_Options * EmbeddingsOptions;` | Parameters used when generating embeddings (model, chunk size, user and throttling). |
| `TLSOptions: TsgcHTTPTLS_Options` | [TsgcHTTPTLS_Options](../types/TsgcHTTPTLS_Options.md) | `__property TsgcHTTPTLS_Options * TLSOptions;` |  |
| `Version: String (read-only)` | `String` | `__property UnicodeString Version /* read-only */;` | Read-only string with the current version of the sgcWebSockets library. |

## Events

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `OnCreateEmbeddingsStart: TsgcOpenAICreateEmbeddingsStart` | [TsgcOpenAICreateEmbeddingsStart](../types/TsgcOpenAICreateEmbeddingsStart.md) | `__property TsgcOpenAICreateEmbeddingsStart OnCreateEmbeddingsStart;` | Fired once when a batch of embeddings starts, reporting the total input size. |
| `OnCreateEmbeddingsProgress: TsgcOpenAICreateEmbeddingsProgress` | [TsgcOpenAICreateEmbeddingsProgress](../types/TsgcOpenAICreateEmbeddingsProgress.md) | `__property TsgcOpenAICreateEmbeddingsProgress OnCreateEmbeddingsProgress;` | Fired after each chunk is processed, reporting the current position in the input. |
| `OnCreateEmbeddingsStop: TsgcOpenAICreateEmbeddingsStop` | [TsgcOpenAICreateEmbeddingsStop](../types/TsgcOpenAICreateEmbeddingsStop.md) | `__property TsgcOpenAICreateEmbeddingsStop OnCreateEmbeddingsStop;` | Fired once when the batch of embeddings has finished. |
| `OnBeforeCreateEmbedding: TsgcOpenAIBeforeCreateEmbedding` | [TsgcOpenAIBeforeCreateEmbedding](../types/TsgcOpenAIBeforeCreateEmbedding.md) | `__property TsgcOpenAIBeforeCreateEmbedding OnBeforeCreateEmbedding;` | Fired before each chunk is sent, allowing the request to be inspected or skipped. |
| `OnAfterCreateEmbedding: TsgcOpenAIAfterCreateEmbedding` | [TsgcOpenAIAfterCreateEmbedding](../types/TsgcOpenAIAfterCreateEmbedding.md) | `__property TsgcOpenAIAfterCreateEmbedding OnAfterCreateEmbedding;` | Fired after each chunk is processed, exposing the OpenAI request and response. |

## Methods

Delphi

```pascal
procedure CreateEmbeddings(const aInput: string);
procedure CreateEmbeddingsFromFile(const aFileName: string);
function GetEmbedding(const aInput, aParams: string): string;
```

C++Builder

```cpp
void __fastcall CreateEmbeddings(const UnicodeString aInput);
void __fastcall CreateEmbeddingsFromFile(const UnicodeString aFileName);
UnicodeString __fastcall GetEmbedding(const UnicodeString aInput, const UnicodeString aParams);
```

| Methods | Description |
| --- | --- |
| `CreateEmbeddings` | Splits the input text into chunks and generates an embedding for each chunk. |
| `CreateEmbeddingsFromFile` | Loads a text file and generates embeddings from its contents. |

