# TsgcAIDatabaseVectorPinecone

unit: sgcAI
Edition: Enterprise

Add `sgcAI` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `PineconeOptions: TsgcHTTPPinecone_Options` | [TsgcHTTPPinecone_Options](../types/TsgcHTTPPinecone_Options.md) | `__property TsgcHTTPPinecone_Options * PineconeOptions;` | Pinecone account credentials and HTTP client options shared by all requests. |
| `PineconeIndexOptions: TsgcAIDBVectorPineconeIndex_Options` | [TsgcAIDBVectorPineconeIndex_Options](../types/TsgcAIDBVectorPineconeIndex_Options.md) | `__property TsgcAIDBVectorPineconeIndex_Options * PineconeIndexOptions;` | Target Pinecone index and project used by upsert and query operations. |
| `TLSOptions: TsgcHTTPTLS_Options` | [TsgcHTTPTLS_Options](../types/TsgcHTTPTLS_Options.md) | `__property TsgcHTTPTLS_Options * TLSOptions;` |  |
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
| `BeginAddData` | Opens a batch of vectors that will be sent to Pinecone in a single upsert call. |
| `EndAddData` | Sends the accumulated vectors to Pinecone in a single upsert request. |
| `AddData` | Queues a single vector inside the current Pinecone upsert batch. |
| `QueryData` | Runs a similarity query against the Pinecone index and returns the raw JSON response. |

