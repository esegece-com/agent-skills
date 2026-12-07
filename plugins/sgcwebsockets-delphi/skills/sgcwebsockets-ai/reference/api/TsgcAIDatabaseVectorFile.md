# TsgcAIDatabaseVectorFile

unit: sgcAI
Edition: Enterprise

Add `sgcAI` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

The component stores the database vectors and prompts in two text files.

The component stores the database vectors and prompts in two text files. This component should be used only for testing purposes, not for production, because it is not optimized when the number of vectors is high.

### Configuration

- **VectorFileOptions:**
  - **InputFilename:** the name of the file used to store the input data.
  - **VectorFilename:** the name of the file used to store the vectors.

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `VectorFileOptions: TsgcDBVectorFileOptions` | [TsgcDBVectorFileOptions](../types/TsgcDBVectorFileOptions.md) | `__property TsgcDBVectorFileOptions * VectorFileOptions;` | File names used to persist the vector embeddings and their matching input text. |
| `Version: String (read-only)` | `String` | `__property UnicodeString Version /* read-only */;` | Read-only sgcWebSockets library version string. |

## Events

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `OnBeginAddData: TsgcAIOnBeginAddData` | [TsgcAIOnBeginAddData](../types/TsgcAIOnBeginAddData.md) | `__property TsgcAIOnBeginAddData OnBeginAddData;` |

## Methods

Delphi

```pascal
procedure BeginAddData;
procedure EndAddData;
procedure AddData(const aInput, aVector: string);
function QueryData(const aVector: string): string;
```

C++Builder

```cpp
void __fastcall BeginAddData();
void __fastcall EndAddData();
void __fastcall AddData(const UnicodeString aInput, const UnicodeString aVector);
UnicodeString __fastcall QueryData(const UnicodeString aVector);
```

| Methods | Description |
| --- | --- |
| `BeginAddData` | Starts a batch ingest by loading the existing vector/input files into memory. |
| `EndAddData` | Flushes the in-memory vector and input buffers to disk, closing the batch. |
| `AddData` | Appends a single input/vector pair to the file-backed store. |
| `QueryData` | Finds the stored input whose vector has the highest cosine similarity to the query vector. |

## Method details

### BeginAddData

Starts a batch ingest by loading the existing vector/input files into memory.

```pascal
procedure BeginAddData;
```

```cpp
void __fastcall BeginAddData();
```

**Remarks**

Call this method before a sequence of AddData calls. It clears the internal buffers and, if the files referenced by VectorFileOptions already exist, loads their content so that new data is appended to the existing store. Finalise the batch with EndAddData.

**Example**

```pascal
oDB.BeginAddData;
try
  oDB.AddData('hello world', vVectorString);
finally
  oDB.EndAddData;
end;
```

### EndAddData

Flushes the in-memory vector and input buffers to disk, closing the batch.

```pascal
procedure EndAddData;
```

```cpp
void __fastcall EndAddData();
```

**Remarks**

Writes both the vector file (**VectorFilename**) and the input file (**InputFilename**) to disk. Pairs the batch opened by BeginAddData; always call it from a `try..finally` block.

**Example**

```pascal
oDB.BeginAddData;
try
  for i := 0 to oList.Count - 1 do
    oDB.AddData(oList[i], oEmbeddings.GetEmbedding(oList[i]));
finally
  oDB.EndAddData;
end;
```

### AddData

Appends a single input/vector pair to the file-backed store.

```pascal
procedure AddData(const aInput, aVector: string);
```

```cpp
void __fastcall AddData(const UnicodeString aInput, const UnicodeString aVector);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aInput` | `const string` | Original text associated with the embedding; TAB/CR/LF characters are stripped before being written to the input file. |
| `aVector` | `const string` | Embedding serialized as a comma-separated list of doubles (as produced by the embeddings provider). |

**Remarks**

Adds the input and its vector as a new entry. Internally the pair is kept row-aligned: row *i* of the input file matches row *i* of the vector file. The files are saved to disk after every call, so the store stays consistent even if the process terminates mid-batch. Must be called between BeginAddData and EndAddData.

**Example**

```pascal
vVector := oEmbeddings.GetEmbedding('the quick brown fox');
oDB.AddData('the quick brown fox', vVector);
```

### QueryData

Finds the stored input whose vector has the highest cosine similarity to the query vector.

```pascal
function QueryData(const aVector: string): string;
```

```cpp
UnicodeString __fastcall QueryData(const UnicodeString aVector);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aVector` | `const string` | Query embedding serialized as a comma-separated list of doubles, typically obtained from the same embeddings model used during ingest. |

**Returns:** The original input text stored for the best-matching vector, or an empty string if the store is empty (`string`)

**Remarks**

Reloads the vector and input files from disk, then computes the cosine similarity between `aVector` and every stored vector, returning the input associated with the highest score. Intended for small data sets and development scenarios; for large corpora use TsgcAIDatabaseVectorPinecone or another dedicated vector database.

**Example**

```pascal
vQuery := oEmbeddings.GetEmbedding('who wrote hamlet?');
vMatch := oDB.QueryData(vQuery);
ShowMessage(vMatch);
```

