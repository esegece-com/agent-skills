# TsgcAIUsageMeter

unit: sgcAI
Edition: Enterprise

Add `sgcAI` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

TsgcAIUsageMeter prices every request of TsgcAIChat, keeps the totals per user and session and enforces budgets.

TsgcAIUsageMeter measures what the AI requests of your application cost. Assign it to the UsageMeter property of TsgcAIChat and every request whose provider reports token usage becomes a usage record with the provider, the model, the user id, the session id, the input, output and cached tokens and the cost, priced with the **Prices** list.

The meter keeps running totals per user and per session, enforces total, daily or monthly **Budgets** before a request is sent, exports the records to CSV or to any TDataSet and can send every request as an OpenTelemetry span to a collector. It does not call any provider itself.

### Quick Start

Add a price, assign the meter to the chat and read the totals after the requests. The prices in the examples are placeholders: use the price list of your provider.

```pascal
oMeter := TsgcAIUsageMeter.Create(nil);
oPrice := oMeter.Prices.Add;
oPrice.Provider := 'openai';
oPrice.Model := 'gpt-6*';
oPrice.InputPerMillion := 1.25;
oPrice.OutputPerMillion := 10;
oPrice.CachedPerMillion := 0.125;

oChat.Provider := aicpOpenAI;
oChat.ChatOptions.ApiKey := 'API_KEY';
oChat.ChatOptions.Model := 'gpt-6-luna';
oChat.UserId := 'user-1';
oChat.UsageMeter := oMeter;

oChat.Chat('Hello');
ShowMessage(Format('user-1 spent %.6f %s and %d tokens',
  [oMeter.TotalCost('user-1'), oMeter.Currency, oMeter.TotalTokens('user-1')]));
```

```cpp
TsgcAIUsageMeter *oMeter = new TsgcAIUsageMeter(this);
TsgcAIUsagePrice *oPrice = oMeter->Prices->Add();
oPrice->Provider = "openai";
oPrice->Model = "gpt-6*";
oPrice->InputPerMillion = 1.25;
oPrice->OutputPerMillion = 10;
oPrice->CachedPerMillion = 0.125;

oChat->Provider = aicpOpenAI;
oChat->ChatOptions->ApiKey = "API_KEY";
oChat->ChatOptions->Model = "gpt-6-luna";
oChat->UserId = "user-1";
oChat->UsageMeter = oMeter;

oChat->Chat("Hello");
ShowMessage(FloatToStr(oMeter->TotalCost("user-1", "")));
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

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `Prices: TsgcAIUsagePrices` | [TsgcAIUsagePrices](../types/TsgcAIUsagePrices.md) | `__property TsgcAIUsagePrices * Prices;` | Price per million tokens of each provider and model. |
| `Budgets: TsgcAIUsageBudgets` | [TsgcAIUsageBudgets](../types/TsgcAIUsageBudgets.md) | `__property TsgcAIUsageBudgets * Budgets;` | Spending limits checked before every request. |
| `Currency: string` | `string` | `__property UnicodeString Currency;` | Currency of the prices, the costs and the budgets. |
| `OpenTelemetry: TsgcAIUsageOpenTelemetry` | [TsgcAIUsageOpenTelemetry](../types/TsgcAIUsageOpenTelemetry.md) | `__property TsgcAIUsageOpenTelemetry * OpenTelemetry;` | Sends every record as an OpenTelemetry span to an OTLP/HTTP collector. |
| `MaxRecords: Integer` | `Integer` | `__property int MaxRecords;` | Maximum number of records kept in memory. |
| `Version: String (read-only)` | `String` | `__property UnicodeString Version /* read-only */;` |  |
| `Records[aIndex: Integer]: TsgcAIUsageRecord (read-only)` | [TsgcAIUsageRecord](../types/TsgcAIUsageRecord.md) | `__property TsgcAIUsageRecord * Records[aIndex: Integer] /* read-only */;` | The usage records kept by the meter, oldest first. |
| `RecordCount: Integer (read-only)` | `Integer` | `__property int RecordCount /* read-only */;` | Number of records kept by the meter. |

## Events

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `OnRecord: TsgcAIUsageRecordEvent` | [TsgcAIUsageRecordEvent](../types/TsgcAIUsageRecordEvent.md) | `__property TsgcAIUsageRecordEvent OnRecord;` | Raised with every new usage record. |
| `OnBudgetExceeded: TsgcAIUsageBudgetExceededEvent` | [TsgcAIUsageBudgetExceededEvent](../types/TsgcAIUsageBudgetExceededEvent.md) | `__property TsgcAIUsageBudgetExceededEvent OnBudgetExceeded;` | Raised when a record makes a budget reach its limit. |

## Methods

Delphi

```pascal
function DoBeforeRequest(aSender: TObject; const aProvider, aModel, aUserId, aSessionId: string; var aError: string): Boolean;
procedure DoUsage(aSender: TObject; const aUsage: TsgcAIChatUsage);
function TotalCost(const aUserId: string = ''; const aSessionId: string = ''): Double;
function TotalTokens(const aUserId: string = ''; const aSessionId: string = ''): Int64;
procedure Clear;
procedure AddUsage(const aUsage: TsgcAIChatUsage);
procedure SaveToCSV(const aFileName: string);
function ToCSV: string;
procedure ExportToDataSet(const aDataSet: TDataSet);
```

C++Builder

```cpp
bool __fastcall DoBeforeRequest(TObject * aSender, const UnicodeString aProvider, const UnicodeString aModel, const UnicodeString aUserId, const UnicodeString aSessionId, UnicodeString &aError);
void __fastcall DoUsage(TObject * aSender, TsgcAIChatUsage * const aUsage);
double __fastcall TotalCost(const UnicodeString aUserId = '', const UnicodeString aSessionId = '');
long long __fastcall TotalTokens(const UnicodeString aUserId = '', const UnicodeString aSessionId = '');
void __fastcall Clear();
void __fastcall AddUsage(TsgcAIChatUsage * const aUsage);
void __fastcall SaveToCSV(const UnicodeString aFileName);
UnicodeString __fastcall ToCSV();
void __fastcall ExportToDataSet(TDataSet * const aDataSet);
```

| Methods | Description |
| --- | --- |
| `TotalCost` | Running cost of every request, of a user, of a session or of a user in a session. |
| `TotalTokens` | Running number of input plus output tokens. |
| `Clear` | Removes the records and resets the totals and the budgets. |
| `AddUsage` | Adds a usage record that did not come from a chat. |
| `SaveToCSV` | Writes the records to a CSV file. |
| `ToCSV` | Returns the records as CSV text. |
| `ExportToDataSet` | Appends one row per record to a dataset. |

## Method details

### TotalCost

Running cost of every request, of a user, of a session or of a user in a session.

```pascal
function TotalCost(const aUserId: string = ''; const aSessionId: string = ''): Double;
```

```cpp
double __fastcall TotalCost(const UnicodeString aUserId = '', const UnicodeString aSessionId = '');
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aUserId` | `const string` | User id, as set in TsgcAIChat.UserId. Empty for any user. |
| `aSessionId` | `const string` | Session id, as set in TsgcAIChat.SessionId. Empty for any session. |

**Returns:** The cost in the currency of the meter. (`Double`)

**Remarks**

Both parameters empty return the cost of every request, only aUserId the cost of that user, only aSessionId the cost of that session and both the cost of that user in that session. The totals are not affected by MaxRecords. **Clear** resets them.

**Example**

```pascal
vAll := oMeter.TotalCost;                      // every request
vUser := oMeter.TotalCost('user-1');           // one user
vSession := oMeter.TotalCost('', 's-42');      // one session
vBoth := oMeter.TotalCost('user-1', 's-42');   // one user in one session
```

### TotalTokens

Running number of input plus output tokens.

```pascal
function TotalTokens(const aUserId: string = ''; const aSessionId: string = ''): Int64;
```

```cpp
long long __fastcall TotalTokens(const UnicodeString aUserId = '', const UnicodeString aSessionId = '');
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aUserId` | `const string` | User id. Empty for any user. |
| `aSessionId` | `const string` | Session id. Empty for any session. |

**Returns:** Number of tokens. (`Int64`)

**Remarks**

Counts input plus output tokens (the input tokens already include the cached ones). The parameters work as in TotalCost.

**Example**

```pascal
vTokens := oMeter.TotalTokens('user-1');
```

### Clear

Removes the records and resets the totals and the budgets.

```pascal
procedure Clear;
```

```cpp
void __fastcall Clear();
```

**Remarks**

After Clear, TotalCost and TotalTokens return 0, RecordCount is 0, every budget starts again from 0 and OnBudgetExceeded can be raised again. Prices and Budgets are kept.

**Example**

```pascal
oMeter.Clear;
```

### AddUsage

Adds a usage record that did not come from a chat.

```pascal
procedure AddUsage(const aUsage: TsgcAIChatUsage);
```

```cpp
void __fastcall AddUsage(TsgcAIChatUsage * const aUsage);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aUsage` | `const TsgcAIChatUsage` | Provider, model, user id, session id and token counts of the request. |

**Remarks**

This is what the meter does with the usage a chat reports: the record gets the current time, negative token counts become 0, the cost is calculated with Prices, the totals are updated, the budgets are checked and **OnRecord** is raised. Use it for usage measured elsewhere, or to load the usage of the current period when the application starts. The meter copies the values, so the caller keeps the ownership of aUsage.

**Example**

```pascal
oUsage := TsgcAIChatUsage.Create;
try
  oUsage.Provider := 'openai';
  oUsage.Model := 'gpt-6-luna';
  oUsage.UserId := 'user-1';
  oUsage.InputTokens := 1200;
  oUsage.OutputTokens := 300;
  oMeter.AddUsage(oUsage);
finally
  oUsage.Free;
end;
```

### SaveToCSV

Writes the records to a CSV file.

```pascal
procedure SaveToCSV(const aFileName: string);
```

```cpp
void __fastcall SaveToCSV(const UnicodeString aFileName);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aFileName` | `const string` | Full path of the file. |

**Remarks**

Writes the text of ToCSV to a UTF-8 file without BOM. An existing file is replaced.

**Example**

```pascal
oMeter.SaveToCSV('usage.csv');
```

### ToCSV

Returns the records as CSV text.

```pascal
function ToCSV: string;
```

```cpp
UnicodeString __fastcall ToCSV();
```

**Returns:** The CSV text. (`string`)

**Remarks**

The first line is the header `Timestamp,Provider,Model,UserId,SessionId,InputTokens,OutputTokens,CachedTokens,Cost`. Lines end with CR LF. The timestamp is local time in ISO 8601 with milliseconds, for example `2026-11-03T10:15:30.250`, and the cost uses a dot as decimal separator, with up to 10 decimals. A field with a comma, a quote, a CR or a LF is quoted as RFC 4180 describes.

**Example**

```pascal
Memo1.Lines.Text := oMeter.ToCSV;
```

### ExportToDataSet

Appends one row per record to a dataset.

```pascal
procedure ExportToDataSet(const aDataSet: TDataSet);
```

```cpp
void __fastcall ExportToDataSet(TDataSet * const aDataSet);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aDataSet` | `const TDataSet` | Open dataset that receives the rows. |

**Remarks**

The dataset must be open. For each record, a row is appended and each value is written to the field with the same name, ignoring case: Timestamp, Provider, Model, UserId, SessionId, InputTokens, OutputTokens, CachedTokens and Cost. Values without a field are skipped, and fields that are not record values are left empty. A Timestamp string field receives ISO 8601 text.

The records are copied first, so the export does not block the chats. When a field cannot take a value, the row is cancelled and the exception is raised again. Only the DB unit is used, so any TDataSet descendant works.

**Example**

```pascal
oMeter.SaveToCSV('usage.csv');
// DataSet1 has the fields Timestamp, UserId, Model, InputTokens,
// OutputTokens and Cost: the other record values are skipped
DataSet1.Open;
oMeter.ExportToDataSet(DataSet1);
```

