# TsgcGridAI

namespace: esegece.sgcGrid
assembly: esegece.sgcGrid
host: none (model, shared by every host)
delphi: TsgcGridAI (unit sgcGrid_AI)

Add `using esegece.sgcGrid;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcGrid_AI

**Package:** sgcGrid, framework neutral, so it serves TsgcVCLGrid and TsgcFMXGrid and also runs on Linux64. Every edition, Community included.

**TsgcGridAI** turns a question in plain language into filters, sorts and highlights of a grid. It asks the AI provider of your choice, or answers with its rule parser when no provider is assigned, which understands questions such as price greater than 100, sort by volume descending and highlight change less than 0. The answer is validated against the columns of the grid before anything is applied, and unknown columns and operators are refused. It implements IsgcUIAIQueryTarget, so an AI query bar can be linked to it. Only the question and a field catalog leave the application: the name, the caption and the type of every field and, when SendSampleValues is True, a few sample values. Row data is never sent.

### How the Answer Is Applied

- Filters are combined with AND through OnFilterRow of the data. A handler you assigned is kept and called first.
- Sorts replace the SortOrder and SortIndex of the columns.
- Highlights are added to the FormatRules of the grid with ApplyToRow, in one of eight styles.
- Group by and row limits are not grid operations: they are ignored and reported in LastExplanation.

Descendants can override BuildFields (the field catalog), DoAskProvider (the only method that talks to the provider) and DoApply.

In .NET the class is TsgcGridAI of esegece.sgcGrid, with AskAsync returning `Task<bool>`, events for On* and OnQueryStateChanged instead of observers. See .NET Ask Your Grid.

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `bool Active { get; set; }` | `bool` | When False, Ask returns False and nothing is sent. True by default. |
| `bool Busy { get; }` | `bool` | Public, read only. The running state, the operations of the last applied answer, its explanation and the last error. |
| `bool CanUndo { get; }` | `bool` | Restores the state from before the last applied answer, one level. |
| `object Grid { get; set; }` | `object` | The grid to query: a TsgcVCLGrid, a TsgcFMXGrid or any IsgcGridDataHost. |
| `TsgcGridData GridData { get; set; }` | [TsgcGridData](../types/TsgcGridData.md) | Public. A data to query instead of a grid; it wins over Grid. |
| `string Language { get; set; }` | `string` | The language of the explanation. Empty writes it in the language of the question. |
| `string LastError { get; }` | `string` | Public, read only. The running state, the operations of the last applied answer, its explanation and the last error. |
| `string LastExplanation { get; }` | `string` | Public, read only. The running state, the operations of the last applied answer, its explanation and the last error. |
| `TsgcGridAIOps LastOps { get; }` | [TsgcGridAIOps](../types/TsgcGridAIOps.md) | Public, read only. The running state, the operations of the last applied answer, its explanation and the last error. |
| `int MaxSampleValues { get; set; }` | `int` | Send a few values of every column with the catalog (True by default), at most MaxSampleValues per column, 0..3, 3 by default. |
| `TsgcUIAIProvider Provider { get; set; }` | [TsgcUIAIProvider](../types/TsgcUIAIProvider.md) | The AI provider. Nil uses the rule parser, with no network and no API key. |
| `bool SendSampleValues { get; set; }` | `bool` | Send a few values of every column with the catalog (True by default), at most MaxSampleValues per column, 0..3, 3 by default. |
| `object TargetControl { get; }` | `object` | |
| `bool UseRuleBasedFallback { get; set; }` | `bool` | The rule parser also answers after a failed provider call. True by default. |

## Events

| Event | Handler | Description |
| --- | --- | --- |
| `OnApplied` | [TsgcUINotifyEvent](../types/TsgcUINotifyEvent.md) | The answer was applied. LastExplanation describes it. |
| `OnBeforeAsk` | [TsgcUIAIBeforeAskEvent](../types/TsgcUIAIBeforeAskEvent.md) | Before a provider call: change aPrompt or set aAllow to False. Not called when the rule parser answers, since nothing is sent. |
| `OnError` | [TsgcUIAIErrorEvent](../types/TsgcUIAIErrorEvent.md) | Nothing was applied: no grid, an empty question, a provider error or an answer that does not fit the columns. |
| `OnQueryStateChanged` | [TsgcUIAIQueryStateEvent](../types/TsgcUIAIQueryStateEvent.md) | |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `bool Ask(string aQuestion)` | `bool` | Asks and applies in the calling thread. True when the answer was applied. |
| `Task<bool> AskAsync(string aQuestion)` | `Task<bool>` | The provider runs in a worker thread and the answer is applied in the main thread. False when a question is already running. |
| `Task<bool> AskAsync(string aQuestion, CancellationToken aToken)` | `Task<bool>` | The provider runs in a worker thread and the answer is applied in the main thread. False when a question is already running. |
| `string BuildPrompt(string aQuestion)` | `string` | The user message that a provider receives, to show what leaves the application. |
| `void Cancel()` | `void` | Cancels the running question; a late answer is dropped. |
| `void Dispose()` | `void` | |
| `void GetFieldCatalog(IList<string> aList)` | `void` | |
| `void GetSuggestions(IList<string> aList)` | `void` | |
| `void Reset()` | `void` | Removes every filter, sort and highlight the component added, and restores the previous filter handler and sort. |
| `TsgcGridData ResolveGridData()` | [TsgcGridData](../types/TsgcGridData.md) | GridData when assigned, else the data of Grid. |
| `void Undo()` | `void` | Restores the state from before the last applied answer, one level. |

