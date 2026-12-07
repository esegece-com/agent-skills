# TsgcAIUsageMeter

unit: sgcAI
Edition: Enterprise

Add `sgcAI` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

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

