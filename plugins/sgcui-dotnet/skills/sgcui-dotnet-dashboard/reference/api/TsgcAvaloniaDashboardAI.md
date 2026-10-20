# TsgcAvaloniaDashboardAI

namespace: esegece.sgcDashboard
assembly: esegece.sgcDashboard.Avalonia
host: Avalonia
delphi: TsgcVCLDashboardAI, TsgcFMXDashboardAI (unit sgcDashboard_AI_VCL)

Add `using esegece.sgcDashboard;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `bool Active { get; set; }` | `bool` |
| `bool ApplyFilters { get; set; }` | `bool` |
| `bool Busy { get; }` | `bool` |
| `bool CanUndo { get; }` | `bool` |
| `object Dashboard { get; set; }` | `object` |
| `List<object> Engines { get; }` | `List<object>` |
| `string Language { get; set; }` | `string` |
| `string LastError { get; }` | `string` |
| `string LastExplanation { get; }` | `string` |
| `string LastFilter { get; }` | `string` |
| `TsgcDashboardAITile LastTile { get; }` | [TsgcDashboardAITile](../types/TsgcDashboardAITile.md) |
| `TsgcUIAIProvider Provider { get; set; }` | [TsgcUIAIProvider](../types/TsgcUIAIProvider.md) |
| `object TargetControl { get; }` | `object` |
| `TsgcDashboardAITiles Tiles { get; }` | [TsgcDashboardAITiles](../types/TsgcDashboardAITiles.md) |
| `bool UseRuleBasedFallback { get; set; }` | `bool` |

## Events

| Event | Handler |
| --- | --- |
| `OnApplied` | [TsgcUINotifyEvent](../types/TsgcUINotifyEvent.md) |
| `OnBeforeAsk` | [TsgcUIAIBeforeAskEvent](../types/TsgcUIAIBeforeAskEvent.md) |
| `OnError` | [TsgcUIAIErrorEvent](../types/TsgcUIAIErrorEvent.md) |
| `OnQueryStateChanged` | [TsgcUIAIQueryStateEvent](../types/TsgcUIAIQueryStateEvent.md) |
| `OnRoute` | [TsgcDashboardAIRouteEvent](../types/TsgcDashboardAIRouteEvent.md) |

## Methods

| Method | Returns |
| --- | --- |
| `bool Ask(string aQuestion)` | `bool` |
| `Task<bool> AskAsync(string aQuestion)` | `Task<bool>` |
| `Task<bool> AskAsync(string aQuestion, CancellationToken aToken)` | `Task<bool>` |
| `void Cancel()` | `void` |
| `void CollectTiles()` | `void` |
| `void Dispose()` | `void` |
| `void GetFieldCatalog(IList<string> aList)` | `void` |
| `void GetSuggestions(IList<string> aList)` | `void` |
| `bool Route(string aQuestion, out int aIndex, out string aQuestionForTile)` | `bool` |
| `void Undo()` | `void` |

