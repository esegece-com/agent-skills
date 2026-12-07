# TsgcAIUsageMeter

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets
delphi unit: sgcAI

Add `using esegece.sgcWebSockets;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `TsgcAIUsageBudgets Budgets { get; set; }` | [TsgcAIUsageBudgets](../types/TsgcAIUsageBudgets.md) |
| `string Currency { get; set; }` | `string` |
| `int MaxRecords { get; set; }` | `int` |
| `TsgcAIUsageOpenTelemetry OpenTelemetry { get; set; }` | [TsgcAIUsageOpenTelemetry](../types/TsgcAIUsageOpenTelemetry.md) |
| `TsgcAIUsagePrices Prices { get; set; }` | [TsgcAIUsagePrices](../types/TsgcAIUsagePrices.md) |
| `int RecordCount { get; }` | `int` |

## Events

| Event | Handler |
| --- | --- |
| `OnBudgetExceeded` | [TsgcAIUsageBudgetExceededEvent](../types/TsgcAIUsageBudgetExceededEvent.md) |
| `OnRecord` | [TsgcAIUsageRecordEvent](../types/TsgcAIUsageRecordEvent.md) |

## Methods

| Method | Returns |
| --- | --- |
| `void AddUsage(TsgcAIChatUsage aUsage)` | `void` |
| `void Clear()` | `void` |
| `void Dispose()` | `void` |
| `bool DoBeforeRequest(object aSender, string aProvider, string aModel, string aUserId, string aSessionId, ref string aError)` | `bool` |
| `void DoUsage(object aSender, TsgcAIChatUsage aUsage)` | `void` |
| `void ExportToDataSet(DataTable aDataSet)` | `void` |
| `TsgcAIUsageRecord Records(int aIndex)` | [TsgcAIUsageRecord](../types/TsgcAIUsageRecord.md) |
| `void SaveToCSV(string aFileName)` | `void` |
| `string ToCSV()` | `string` |
| `double TotalCost(string aUserId, string aSessionId)` | `double` |
| `long TotalTokens(string aUserId, string aSessionId)` | `long` |

