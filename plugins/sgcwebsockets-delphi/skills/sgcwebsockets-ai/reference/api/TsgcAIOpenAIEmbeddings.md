# TsgcAIOpenAIEmbeddings

unit: sgcAI
Edition: Enterprise

Add `sgcAI` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

Embeddings are a way to represent words, phrases, or even other types of data, like images or audio, in a numerical form.

Embeddings are a way to represent words, phrases, or even other types of data, like images or audio, in a numerical form. It's like turning words or data into numbers so that computers can understand and work with them better.

Imagine you have a bunch of words, like "dog," "cat," and "bird." These words have meaning, right? Well, embeddings assign each word a unique set of numbers (vectors) that capture their meaning and relationships to other words.

For example, the word "dog" might be represented as [0.5, 0.2, -0.7], "cat" as [0.8, -0.3, 0.1], and "bird" as [0.3, 0.9, 0.4]. The numbers in the vectors carry information about the characteristics of each word, like whether they are related to animals or how similar they are to each other.

The amazing thing is that embeddings can be learned from large amounts of data, so they can figure out similarities and differences between words automatically. These numerical representations help AI algorithms understand language and make sense of complex patterns, which is crucial in various applications like language translation, sentiment analysis, and recommendation systems. They also make it easier and faster for AI models to process information and provide more accurate results!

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

## Method details

### CreateEmbeddings

Splits the input text into chunks and generates an embedding for each chunk.

```pascal
procedure CreateEmbeddings(const aInput: string);
```

```cpp
void __fastcall CreateEmbeddings(const UnicodeString aInput);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aInput` | `const string` | Text from which the embeddings will be generated. |

**Remarks**

Walks the input string in steps of `EmbeddingsOptions.ChunkSize` characters and, for each chunk, performs a call to the OpenAI embeddings endpoint using the model configured in EmbeddingsOptions. The batch is bracketed by OnCreateEmbeddingsStart and OnCreateEmbeddingsStop, and each individual chunk fires OnBeforeCreateEmbedding, OnAfterCreateEmbedding and OnCreateEmbeddingsProgress. When Database is assigned the resulting vectors are stored automatically. If `WaitStoringData` is greater than zero, the call sleeps for that many milliseconds between chunks.

**Example**

```pascal
oEmbeddings.OpenAIOptions.ApiKey := 'sk-...';
oEmbeddings.EmbeddingsOptions.Model := 'text-embedding-3-small';
oEmbeddings.EmbeddingsOptions.ChunkSize := 2048;
oEmbeddings.Database := oFileDB;
oEmbeddings.CreateEmbeddings('The quick brown fox jumps over the lazy dog.');
```

### CreateEmbeddingsFromFile

Loads a text file and generates embeddings from its contents.

```pascal
procedure CreateEmbeddingsFromFile(const aFileName: string);
```

```cpp
void __fastcall CreateEmbeddingsFromFile(const UnicodeString aFileName);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aFileName` | `const string` | Full path of the text file to read. |

**Remarks**

Convenience wrapper around CreateEmbeddings: loads the given text file into memory and then processes the whole content using the same chunking, event and storage behaviour. The file is read with a `TStringList`, so any text file supported by Delphi can be used. Typical use cases are ingesting documentation, FAQ documents or transcripts into a vector database.

**Example**

```pascal
oEmbeddings.OpenAIOptions.ApiKey := 'sk-...';
oEmbeddings.Database := oFileDB;
oEmbeddings.CreateEmbeddingsFromFile('C:\data\knowledge-base.txt');
```

