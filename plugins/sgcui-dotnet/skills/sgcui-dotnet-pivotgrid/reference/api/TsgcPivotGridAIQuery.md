# TsgcPivotGridAIQuery

namespace: esegece.sgcPivotGrid
assembly: esegece.sgcPivotGrid.sgcWebSockets
host: none (model, shared by every host)
delphi: TsgcPivotGridAIQuery (unit sgcPivotGridWS_AI)

Add `using esegece.sgcPivotGrid;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `bool Active { get; set; }` | `bool` |
| `bool Busy { get; }` | `bool` |
| `bool CanUndo { get; }` | `bool` |
| `TsgcAI_Chat Chat { get; set; }` | `TsgcAI_Chat` |
| `TsgcPivotEngine Engine { get; set; }` | [TsgcPivotEngine](../types/TsgcPivotEngine.md) |
| `string Language { get; set; }` | `string` |
| `string LastError { get; }` | `string` |
| `string LastExplanation { get; }` | `string` |
| `TsgcPivotAILayout LastLayout { get; }` | [TsgcPivotAILayout](../types/TsgcPivotAILayout.md) |
| `int MaxSampleValues { get; set; }` | `int` |
| `TsgcUINotifyEvent OnApplied { get; set; }` | [TsgcUINotifyEvent](../types/TsgcUINotifyEvent.md) |
| `TsgcPivotAIBeforeAskEvent OnBeforeAsk { get; set; }` | [TsgcPivotAIBeforeAskEvent](../types/TsgcPivotAIBeforeAskEvent.md) |
| `TsgcPivotAIErrorEvent OnError { get; set; }` | [TsgcPivotAIErrorEvent](../types/TsgcPivotAIErrorEvent.md) |
| `TsgcPivotAILayoutEvent OnLayout { get; set; }` | [TsgcPivotAILayoutEvent](../types/TsgcPivotAILayoutEvent.md) |
| `object PivotGrid { get; set; }` | `object` |
| `TsgcUIAIProvider Provider { get; set; }` | [TsgcUIAIProvider](../types/TsgcUIAIProvider.md) |
| `bool ReplaceLayout { get; set; }` | `bool` |
| `bool SendSampleValues { get; set; }` | `bool` |
| `object TargetControl { get; }` | `object` |

## Events

| Event | Handler |
| --- | --- |
| `OnQueryStateChanged` | [TsgcUIAIQueryStateEvent](../types/TsgcUIAIQueryStateEvent.md) |

## Methods

| Method | Returns |
| --- | --- |
| `bool Ask(string aQuestion)` | `bool` |
| `Task<bool> AskAsync(string aQuestion)` | `Task<bool>` |
| `Task<bool> AskAsync(string aQuestion, CancellationToken aToken)` | `Task<bool>` |
| `string BuildPrompt(string aQuestion)` | `string` |
| `void Cancel()` | `void` |
| `void Dispose()` | `void` |
| `void GetFieldCatalog(IList<string> aList)` | `void` |
| `void GetSuggestions(IList<string> aList)` | `void` |
| `TsgcPivotEngine ResolveEngine()` | [TsgcPivotEngine](../types/TsgcPivotEngine.md) |
| `void Undo()` | `void` |
| `bool ValidateLayoutJSON(string aJSON, TsgcPivotAILayout aLayout)` | `bool` |

