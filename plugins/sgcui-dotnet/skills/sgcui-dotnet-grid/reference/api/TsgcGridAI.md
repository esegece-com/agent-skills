# TsgcGridAI

namespace: esegece.sgcGrid
assembly: esegece.sgcGrid
host: none (model, shared by every host)
delphi: TsgcGridAI (unit sgcGrid_AI)

Add `using esegece.sgcGrid;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `bool Active { get; set; }` | `bool` |
| `bool Busy { get; }` | `bool` |
| `bool CanUndo { get; }` | `bool` |
| `object Grid { get; set; }` | `object` |
| `TsgcGridData GridData { get; set; }` | [TsgcGridData](../types/TsgcGridData.md) |
| `string Language { get; set; }` | `string` |
| `string LastError { get; }` | `string` |
| `string LastExplanation { get; }` | `string` |
| `TsgcGridAIOps LastOps { get; }` | [TsgcGridAIOps](../types/TsgcGridAIOps.md) |
| `int MaxSampleValues { get; set; }` | `int` |
| `TsgcUIAIProvider Provider { get; set; }` | [TsgcUIAIProvider](../types/TsgcUIAIProvider.md) |
| `bool SendSampleValues { get; set; }` | `bool` |
| `object TargetControl { get; }` | `object` |
| `bool UseRuleBasedFallback { get; set; }` | `bool` |

## Events

| Event | Handler |
| --- | --- |
| `OnApplied` | [TsgcUINotifyEvent](../types/TsgcUINotifyEvent.md) |
| `OnBeforeAsk` | [TsgcUIAIBeforeAskEvent](../types/TsgcUIAIBeforeAskEvent.md) |
| `OnError` | [TsgcUIAIErrorEvent](../types/TsgcUIAIErrorEvent.md) |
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
| `void Reset()` | `void` |
| `TsgcGridData ResolveGridData()` | [TsgcGridData](../types/TsgcGridData.md) |
| `void Undo()` | `void` |

