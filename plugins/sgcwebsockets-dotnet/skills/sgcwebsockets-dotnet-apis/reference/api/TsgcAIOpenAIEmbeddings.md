# TsgcAIOpenAIEmbeddings

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets
delphi unit: sgcAI

Add `using esegece.sgcWebSockets;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Overview

Embeddings are a way to represent words, phrases, or even other types of data, like images or audio, in a numerical form.

Embeddings are a way to represent words, phrases, or even other types of data, like images or audio, in a numerical form. It's like turning words or data into numbers so that computers can understand and work with them better.

Imagine you have a bunch of words, like "dog," "cat," and "bird." These words have meaning, right? Well, embeddings assign each word a unique set of numbers (vectors) that capture their meaning and relationships to other words.

For example, the word "dog" might be represented as [0.5, 0.2, -0.7], "cat" as [0.8, -0.3, 0.1], and "bird" as [0.3, 0.9, 0.4]. The numbers in the vectors carry information about the characteristics of each word, like whether they are related to animals or how similar they are to each other.

The amazing thing is that embeddings can be learned from large amounts of data, so they can figure out similarities and differences between words automatically. These numerical representations help AI algorithms understand language and make sense of complex patterns, which is crucial in various applications like language translation, sentiment analysis, and recommendation systems. They also make it easier and faster for AI models to process information and provide more accurate results!

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `TsgcAI_Database_Vector Database { get; set; }` | [TsgcAI_Database_Vector](../types/TsgcAI_Database_Vector.md) | Vector database component used to persist the generated embeddings. |
| `TsgcOpenAI_Embeddings_Options EmbeddingsOptions { get; set; }` | [TsgcOpenAI_Embeddings_Options](../types/TsgcOpenAI_Embeddings_Options.md) | Parameters used when generating embeddings (model, chunk size, user and throttling). |
| `TsgcHTTPOpenAI_Options OpenAIOptions { get; set; }` | [TsgcHTTPOpenAI_Options](../types/TsgcHTTPOpenAI_Options.md) | Connection settings for the OpenAI API (API key, organization, logging and retry). |

## Events

| Event | Handler | Description |
| --- | --- | --- |
| `OnAfterCreateEmbedding` | [TsgcOpenAIAfterCreateEmbedding](../types/TsgcOpenAIAfterCreateEmbedding.md) | Fired after each chunk is processed, exposing the OpenAI request and response. |
| `OnBeforeCreateEmbedding` | [TsgcOpenAIBeforeCreateEmbedding](../types/TsgcOpenAIBeforeCreateEmbedding.md) | Fired before each chunk is sent, allowing the request to be inspected or skipped. |
| `OnCreateEmbeddingsProgress` | [TsgcOpenAICreateEmbeddingsProgress](../types/TsgcOpenAICreateEmbeddingsProgress.md) | Fired after each chunk is processed, reporting the current position in the input. |
| `OnCreateEmbeddingsStart` | [TsgcOpenAICreateEmbeddingsStart](../types/TsgcOpenAICreateEmbeddingsStart.md) | Fired once when a batch of embeddings starts, reporting the total input size. |
| `OnCreateEmbeddingsStop` | [TsgcOpenAICreateEmbeddingsStop](../types/TsgcOpenAICreateEmbeddingsStop.md) | Fired once when the batch of embeddings has finished. |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `void CreateEmbeddings(string aInput)` | `void` | Splits the input text into chunks and generates an embedding for each chunk. |
| `void CreateEmbeddingsFromFile(string aFileName)` | `void` | Loads a text file and generates embeddings from its contents. |
| `void Dispose()` | `void` | |
| `string GetEmbedding(string aInput, string aParams)` | `string` | |

## Method details

### CreateEmbeddings

Splits the input text into chunks and generates an embedding for each chunk.

```csharp
void CreateEmbeddings(string aInput);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aInput` | `string` | Text from which the embeddings will be generated. |

**Remarks**

Walks the input string in steps of `EmbeddingsOptions.ChunkSize` characters and, for each chunk, performs a call to the OpenAI embeddings endpoint using the model configured in EmbeddingsOptions. The batch is bracketed by OnCreateEmbeddingsStart and OnCreateEmbeddingsStop, and each individual chunk fires OnBeforeCreateEmbedding, OnAfterCreateEmbedding and OnCreateEmbeddingsProgress. When Database is assigned the resulting vectors are stored automatically. If `WaitStoringData` is greater than zero, the call sleeps for that many milliseconds between chunks.

### CreateEmbeddingsFromFile

Loads a text file and generates embeddings from its contents.

```csharp
void CreateEmbeddingsFromFile(string aFileName);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aFileName` | `string` | Full path of the text file to read. |

**Remarks**

Convenience wrapper around CreateEmbeddings: loads the given text file into memory and then processes the whole content using the same chunking, event and storage behaviour. The file is read with a `TStringList`, so any text file supported by Delphi can be used. Typical use cases are ingesting documentation, FAQ documents or transcripts into a vector database.

