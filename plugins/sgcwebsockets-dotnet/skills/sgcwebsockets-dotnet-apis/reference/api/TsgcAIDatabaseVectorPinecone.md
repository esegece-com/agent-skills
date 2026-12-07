# TsgcAIDatabaseVectorPinecone

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets
delphi unit: sgcAI

Add `using esegece.sgcWebSockets;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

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

| Property | Type | Description |
| --- | --- | --- |
| `TsgcAIDBVectorPineconeIndex_Options PineconeIndexOptions { get; set; }` | [TsgcAIDBVectorPineconeIndex_Options](../types/TsgcAIDBVectorPineconeIndex_Options.md) | Target Pinecone index and project used by upsert and query operations. |
| `TsgcHTTPPinecone_Options PineconeOptions { get; set; }` | [TsgcHTTPPinecone_Options](../types/TsgcHTTPPinecone_Options.md) | Pinecone account credentials and HTTP client options shared by all requests. |

## Events

| Event | Handler | Description |
| --- | --- | --- |
| `OnBeginAddData` | [TsgcAIOnBeginAddData](../types/TsgcAIOnBeginAddData.md) | |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `void AddData(string aInput, string aVector)` | `void` | Queues a single vector inside the current Pinecone upsert batch. |
| `void BeginAddData()` | `void` | Opens a batch of vectors that will be sent to Pinecone in a single upsert call. |
| `void Dispose()` | `void` | |
| `void EndAddData()` | `void` | Sends the accumulated vectors to Pinecone in a single upsert request. |
| `string QueryData(string aVector)` | `string` | Runs a similarity query against the Pinecone index and returns the raw JSON response. |

## Method details

### AddData

Queues a single vector inside the current Pinecone upsert batch.

```csharp
void AddData(string aInput, string aVector);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aInput` | `string` | Original text associated with the embedding; kept for user reference (the generated vector Id is derived from an internal counter, optionally prefixed by `IdLabel`). |
| `aVector` | `string` | Embedding serialized as a comma-separated list of doubles; it is parsed into a float array and stored in the Pinecone upsert payload. |

**Remarks**

Creates a new upsert record and appends it to the batch opened by BeginAddData. No HTTP traffic is generated until EndAddData is called. Each record is assigned an automatically incremented Id; dimensionality of the vector must match the one configured for the Pinecone index.

### BeginAddData

Opens a batch of vectors that will be sent to Pinecone in a single upsert call.

```csharp
void BeginAddData();
```

**Remarks**

Allocates the internal upsert request object. Subsequent AddData calls accumulate vectors in memory, and EndAddData sends them to Pinecone in one HTTP request, which is far more efficient than upserting one vector at a time.

### EndAddData

Sends the accumulated vectors to Pinecone in a single upsert request.

```csharp
void EndAddData();
```

**Remarks**

Builds a `VectorsUpsert` call against the index configured in PineconeIndexOptions (IndexName + ProjectId) and sends every vector queued by AddData. Always call it from a `try..finally` block to guarantee that network resources are released.

### QueryData

Runs a similarity query against the Pinecone index and returns the raw JSON response.

```csharp
string QueryData(string aVector);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aVector` | `string` | Query embedding serialized as a comma-separated list of doubles; must match the dimensionality of the target Pinecone index. |

**Returns:** JSON string returned by Pinecone, containing the list of matching vector ids and their similarity scores (`string`)

**Remarks**

Issues a `VectorsQuery` REST call to the index configured in PineconeIndexOptions. The response is returned verbatim so the caller can parse matches, scores and metadata as needed. Dimensionality of `aVector` must match the one used during ingest.

