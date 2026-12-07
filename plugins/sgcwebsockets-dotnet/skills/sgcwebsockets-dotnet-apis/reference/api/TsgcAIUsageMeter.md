# TsgcAIUsageMeter

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets
delphi unit: sgcAI

Add `using esegece.sgcWebSockets;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Overview

TsgcAIUsageMeter prices every request of TsgcAIChat, keeps the totals per user and session and enforces budgets.

TsgcAIUsageMeter measures what the AI requests of your application cost. Assign it to the UsageMeter property of TsgcAIChat and every request whose provider reports token usage becomes a usage record with the provider, the model, the user id, the session id, the input, output and cached tokens and the cost, priced with the **Prices** list.

The meter keeps running totals per user and per session, enforces total, daily or monthly **Budgets** before a request is sent, exports the records to CSV or to any TDataSet and can send every request as an OpenTelemetry span to a collector. It does not call any provider itself.

### Quick Start

Add a price, assign the meter to the chat and read the totals after the requests. The prices in the examples are placeholders: use the price list of your provider.

```csharp
var meter = new TsgcAIUsageMeter();
var price = meter.Prices.Add();
price.Provider = "openai";
price.Model = "gpt-6*";
price.InputPerMillion = 1.25;
price.OutputPerMillion = 10;
price.CachedPerMillion = 0.125;

chat.Provider = TsgcAIChatProvider.aicpOpenAI;
chat.ChatOptions.ApiKey = "API_KEY";
chat.ChatOptions.Model = "gpt-6-luna";
chat.UserId = "user-1";
chat.UsageMeter = meter;

chat.Chat("Hello");
Console.WriteLine(meter.TotalCost("user-1"));
```

### Usage and Cost

How the cost is calculated, how a price is matched to a provider and a model, the JSON format of a price list, the totals and the export are described in Usage and Cost.

### Budgets

A budget limits the cost or the tokens of the application, of each user or of each session, in total, per day or per month. When a budget is reached the next request is refused before it reaches the provider. Read more in Budgets.

### OpenTelemetry

Set **OpenTelemetry.Enabled** and **OpenTelemetry.Endpoint** and every request is sent as a span that follows the OpenTelemetry GenAI conventions to an OTLP/HTTP collector, without blocking the chat. Read more in OpenTelemetry.

### Threads

The meter is thread safe. One meter can serve several TsgcAIChat components used from several threads. **OnRecord** and **OnBudgetExceeded** are called from the thread of the chat that made the request, after the internal lock is released, so synchronize with the main thread before you update visual controls.

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `TsgcAIUsageBudgets Budgets { get; set; }` | [TsgcAIUsageBudgets](../types/TsgcAIUsageBudgets.md) | Spending limits checked before every request. |
| `string Currency { get; set; }` | `string` | Currency of the prices, the costs and the budgets. |
| `int MaxRecords { get; set; }` | `int` | Maximum number of records kept in memory. |
| `TsgcAIUsageOpenTelemetry OpenTelemetry { get; set; }` | [TsgcAIUsageOpenTelemetry](../types/TsgcAIUsageOpenTelemetry.md) | Sends every record as an OpenTelemetry span to an OTLP/HTTP collector. |
| `TsgcAIUsagePrices Prices { get; set; }` | [TsgcAIUsagePrices](../types/TsgcAIUsagePrices.md) | Price per million tokens of each provider and model. |
| `int RecordCount { get; }` | `int` | Number of records kept by the meter. |

## Events

| Event | Handler | Description |
| --- | --- | --- |
| `OnBudgetExceeded` | [TsgcAIUsageBudgetExceededEvent](../types/TsgcAIUsageBudgetExceededEvent.md) | Raised when a record makes a budget reach its limit. |
| `OnRecord` | [TsgcAIUsageRecordEvent](../types/TsgcAIUsageRecordEvent.md) | Raised with every new usage record. |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `void AddUsage(TsgcAIChatUsage aUsage)` | `void` | Adds a usage record that did not come from a chat. |
| `void Clear()` | `void` | Removes the records and resets the totals and the budgets. |
| `void Dispose()` | `void` | |
| `bool DoBeforeRequest(object aSender, string aProvider, string aModel, string aUserId, string aSessionId, ref string aError)` | `bool` | |
| `void DoUsage(object aSender, TsgcAIChatUsage aUsage)` | `void` | |
| `void ExportToDataSet(DataTable aDataSet)` | `void` | Appends one row per record to a dataset. |
| `TsgcAIUsageRecord Records(int aIndex)` | [TsgcAIUsageRecord](../types/TsgcAIUsageRecord.md) | The usage records kept by the meter, oldest first. |
| `void SaveToCSV(string aFileName)` | `void` | Writes the records to a CSV file. |
| `string ToCSV()` | `string` | Returns the records as CSV text. |
| `double TotalCost(string aUserId, string aSessionId)` | `double` | Running cost of every request, of a user, of a session or of a user in a session. |
| `long TotalTokens(string aUserId, string aSessionId)` | `long` | Running number of input plus output tokens. |

## Method details

### AddUsage

Adds a usage record that did not come from a chat.

```csharp
void AddUsage(TsgcAIChatUsage aUsage);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aUsage` | `TsgcAIChatUsage` | Provider, model, user id, session id and token counts of the request. |

**Remarks**

This is what the meter does with the usage a chat reports: the record gets the current time, negative token counts become 0, the cost is calculated with Prices, the totals are updated, the budgets are checked and **OnRecord** is raised. Use it for usage measured elsewhere, or to load the usage of the current period when the application starts. The meter copies the values, so the caller keeps the ownership of aUsage.

### Clear

Removes the records and resets the totals and the budgets.

```csharp
void Clear();
```

**Remarks**

After Clear, TotalCost and TotalTokens return 0, RecordCount is 0, every budget starts again from 0 and OnBudgetExceeded can be raised again. Prices and Budgets are kept.

### ExportToDataSet

Appends one row per record to a dataset.

```csharp
void ExportToDataSet(DataTable aDataSet);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aDataSet` | `DataTable` | Open dataset that receives the rows. |

**Remarks**

The dataset must be open. For each record, a row is appended and each value is written to the field with the same name, ignoring case: Timestamp, Provider, Model, UserId, SessionId, InputTokens, OutputTokens, CachedTokens and Cost. Values without a field are skipped, and fields that are not record values are left empty. A Timestamp string field receives ISO 8601 text.

The records are copied first, so the export does not block the chats. When a field cannot take a value, the row is cancelled and the exception is raised again. Only the DB unit is used, so any TDataSet descendant works.

### SaveToCSV

Writes the records to a CSV file.

```csharp
void SaveToCSV(string aFileName);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aFileName` | `string` | Full path of the file. |

**Remarks**

Writes the text of ToCSV to a UTF-8 file without BOM. An existing file is replaced.

### ToCSV

Returns the records as CSV text.

```csharp
string ToCSV();
```

**Returns:** The CSV text. (`string`)

**Remarks**

The first line is the header `Timestamp,Provider,Model,UserId,SessionId,InputTokens,OutputTokens,CachedTokens,Cost`. Lines end with CR LF. The timestamp is local time in ISO 8601 with milliseconds, for example `2026-11-03T10:15:30.250`, and the cost uses a dot as decimal separator, with up to 10 decimals. A field with a comma, a quote, a CR or a LF is quoted as RFC 4180 describes.

### TotalCost

Running cost of every request, of a user, of a session or of a user in a session.

```csharp
double TotalCost(string aUserId, string aSessionId);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aUserId` | `string` | User id, as set in TsgcAIChat.UserId. Empty for any user. |
| `aSessionId` | `string` | Session id, as set in TsgcAIChat.SessionId. Empty for any session. |

**Returns:** The cost in the currency of the meter. (`double`)

**Remarks**

Both parameters empty return the cost of every request, only aUserId the cost of that user, only aSessionId the cost of that session and both the cost of that user in that session. The totals are not affected by MaxRecords. **Clear** resets them.

### TotalTokens

Running number of input plus output tokens.

```csharp
long TotalTokens(string aUserId, string aSessionId);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aUserId` | `string` | User id. Empty for any user. |
| `aSessionId` | `string` | Session id. Empty for any session. |

**Returns:** Number of tokens. (`long`)

**Remarks**

Counts input plus output tokens (the input tokens already include the cached ones). The parameters work as in TotalCost.

