# TsgcAIDatabaseVectorFile

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets
delphi unit: sgcAI

Add `using esegece.sgcWebSockets;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Overview

The component stores the database vectors and prompts in two text files.

The component stores the database vectors and prompts in two text files. This component should be used only for testing purposes, not for production, because it is not optimized when the number of vectors is high.

### Configuration

- **VectorFileOptions:**
  - **InputFilename:** the name of the file used to store the input data.
  - **VectorFilename:** the name of the file used to store the vectors.

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `TsgcDBVectorFileOptions VectorFileOptions { get; set; }` | [TsgcDBVectorFileOptions](../types/TsgcDBVectorFileOptions.md) | File names used to persist the vector embeddings and their matching input text. |

## Events

| Event | Handler | Description |
| --- | --- | --- |
| `OnBeginAddData` | [TsgcAIOnBeginAddData](../types/TsgcAIOnBeginAddData.md) | |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `void AddData(string aInput, string aVector)` | `void` | Appends a single input/vector pair to the file-backed store. |
| `void BeginAddData()` | `void` | Starts a batch ingest by loading the existing vector/input files into memory. |
| `void EndAddData()` | `void` | Flushes the in-memory vector and input buffers to disk, closing the batch. |
| `string QueryData(string aVector)` | `string` | Finds the stored input whose vector has the highest cosine similarity to the query vector. |

## Method details

### AddData

Appends a single input/vector pair to the file-backed store.

```csharp
void AddData(string aInput, string aVector);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aInput` | `string` | Original text associated with the embedding; TAB/CR/LF characters are stripped before being written to the input file. |
| `aVector` | `string` | Embedding serialized as a comma-separated list of doubles (as produced by the embeddings provider). |

**Remarks**

Adds the input and its vector as a new entry. Internally the pair is kept row-aligned: row i of the input file matches row i of the vector file. The files are saved to disk after every call, so the store stays consistent even if the process terminates mid-batch. Must be called between BeginAddData and EndAddData.

### BeginAddData

Starts a batch ingest by loading the existing vector/input files into memory.

```csharp
void BeginAddData();
```

**Remarks**

Call this method before a sequence of AddData calls. It clears the internal buffers and, if the files referenced by VectorFileOptions already exist, loads their content so that new data is appended to the existing store. Finalise the batch with EndAddData.

### EndAddData

Flushes the in-memory vector and input buffers to disk, closing the batch.

```csharp
void EndAddData();
```

**Remarks**

Writes both the vector file (**VectorFilename**) and the input file (**InputFilename**) to disk. Pairs the batch opened by BeginAddData; always call it from a `try..finally` block.

### QueryData

Finds the stored input whose vector has the highest cosine similarity to the query vector.

```csharp
string QueryData(string aVector);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aVector` | `string` | Query embedding serialized as a comma-separated list of doubles, typically obtained from the same embeddings model used during ingest. |

**Returns:** The original input text stored for the best-matching vector, or an empty string if the store is empty (`string`)

**Remarks**

Reloads the vector and input files from disk, then computes the cosine similarity between `aVector` and every stored vector, returning the input associated with the highest score. Intended for small data sets and development scenarios; for large corpora use TsgcAIDatabaseVectorPinecone or another dedicated vector database.

