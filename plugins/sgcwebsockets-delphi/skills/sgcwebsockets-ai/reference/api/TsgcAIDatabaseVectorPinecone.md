# TsgcAIDatabaseVectorPinecone

unit: sgcAI
Edition: Enterprise

Add `sgcAI` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

TsgcAIDatabaseVectorPinecone component.

The component is based on the REST Pinecone API client which allows you to create / update / delete indexes and vectors.

### Configuration

- **PineconeOptions:**
  - **ApiKey:** configure here the API Key provided by pinecone which can be obtained from your pinecone account.
  - **Environment:** by default is the free account "us-west4-gcp-free".
  - **LogOptions:** configure here if you want to store the HTTP requests in a text file.

- **PineconeIndexOptions:**
  - **IndexName:** the name of the index used to store or query the data.
  - **ProjectId:** the id of the project.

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

## Method details

### BeginAddData

Opens a batch of vectors that will be sent to Pinecone in a single upsert call.

```pascal
procedure BeginAddData;
```

```cpp
void __fastcall BeginAddData();
```

**Remarks**

Allocates the internal upsert request object. Subsequent AddData calls accumulate vectors in memory, and EndAddData sends them to Pinecone in one HTTP request, which is far more efficient than upserting one vector at a time.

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

### EndAddData

Sends the accumulated vectors to Pinecone in a single upsert request.

```pascal
procedure EndAddData;
```

```cpp
void __fastcall EndAddData();
```

**Remarks**

Builds a `VectorsUpsert` call against the index configured in PineconeIndexOptions (IndexName + ProjectId) and sends every vector queued by AddData. Always call it from a `try..finally` block to guarantee that network resources are released.

**Example**

```pascal
oDB.BeginAddData;
try
  oDB.AddData('hello world', vVector1);
  oDB.AddData('foo bar',     vVector2);
finally
  oDB.EndAddData;
end;
```

### AddData

Queues a single vector inside the current Pinecone upsert batch.

```pascal
procedure AddData(const aInput, aVector: string);
```

```cpp
void __fastcall AddData(const UnicodeString aInput, const UnicodeString aVector);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aInput` | `const string` | Original text associated with the embedding; kept for user reference (the generated vector Id is derived from an internal counter, optionally prefixed by `IdLabel`). |
| `aVector` | `const string` | Embedding serialized as a comma-separated list of doubles; it is parsed into a float array and stored in the Pinecone upsert payload. |

**Remarks**

Creates a new upsert record and appends it to the batch opened by BeginAddData. No HTTP traffic is generated until EndAddData is called. Each record is assigned an automatically incremented Id; dimensionality of the vector must match the one configured for the Pinecone index.

**Example**

```pascal
oDB.AddData('the quick brown fox', oEmbeddings.GetEmbedding('the quick brown fox'));
```

### QueryData

Runs a similarity query against the Pinecone index and returns the raw JSON response.

```pascal
function QueryData(const aVector: string): string;
```

```cpp
UnicodeString __fastcall QueryData(const UnicodeString aVector);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aVector` | `const string` | Query embedding serialized as a comma-separated list of doubles; must match the dimensionality of the target Pinecone index. |

**Returns:** JSON string returned by Pinecone, containing the list of matching vector ids and their similarity scores (`string`)

**Remarks**

Issues a `VectorsQuery` REST call to the index configured in PineconeIndexOptions. The response is returned verbatim so the caller can parse matches, scores and metadata as needed. Dimensionality of `aVector` must match the one used during ingest.

**Example**

```pascal
vQuery  := oEmbeddings.GetEmbedding('who wrote hamlet?');
vResult := oDB.QueryData(vQuery);
Memo1.Lines.Text := vResult;
```

