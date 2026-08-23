# TsgcAIDatabaseVectorFile

unit: sgcAI
Edition: Standard

Add `sgcAI` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `VectorFileOptions: TsgcDBVectorFileOptions` | [TsgcDBVectorFileOptions](../types/TsgcDBVectorFileOptions.md) | `__property TsgcDBVectorFileOptions * VectorFileOptions;` | File names used to persist the vector embeddings and their matching input text. |
| `Version: String (read-only)` | `String` | `__property UnicodeString Version /* read-only */;` | Read-only sgcWebSockets library version string. |

## Events

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `OnBeginAddData: TsgcAIOnBeginAddData` | [TsgcAIOnBeginAddData](../types/TsgcAIOnBeginAddData.md) | `__property TsgcAIOnBeginAddData * OnBeginAddData;` |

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

