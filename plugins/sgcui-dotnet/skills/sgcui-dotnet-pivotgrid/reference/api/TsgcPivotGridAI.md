# TsgcPivotGridAI

namespace: esegece.sgcPivotGrid
assembly: esegece.sgcPivotGrid
host: none (model, shared by every host)
delphi: TsgcPivotGridAI (unit sgcPivotGrid_AI)

Add `using esegece.sgcPivotGrid;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcPivotGrid_AI

**Package:** sgcPivotGrid, framework neutral, so it serves TsgcVCLPivotGrid and TsgcFMXPivotGrid and also runs on Linux64. Every edition, Community included, except Undo: it uses the layout support of sgcPivotGrid_Layout, which the Community edition does not compile (SGC_PIVOTGRID_ADVANCED), the same as the old bridge.

**TsgcPivotGridAI** turns a question in plain language, such as sales by region and quarter, into the layout of a pivot. It sends the question and the field catalog to the AI provider of your choice, validates the JSON answer against the fields of the engine and applies it in one recalculation. The source rows are never sent. The pivot has no rule parser, so a provider is required: without one, Ask fires OnError with "No AI provider is assigned.". It implements IsgcUIAIQueryTarget, so an AI query bar can be linked to it, and its suggestions are built from the field captions.

The sgcWebSockets bridge TsgcPivotGridAIQuery is a subclass that adds the Chat property.

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `bool Active { get; set; }` | `bool` | When False, Ask and AskAsync return False and do nothing. True by default. |
| `bool Busy { get; }` | `bool` | Public, read only. The running state, the layout of the last answer, its explanation and the last error. |
| `bool CanUndo { get; }` | `bool` | Restores the layout from before the last applied answer, one level. Not available in the Community edition. |
| `TsgcPivotEngine Engine { get; set; }` | [TsgcPivotEngine](../types/TsgcPivotEngine.md) | Public. An engine to use without a grid; it wins over PivotGrid. |
| `string Language { get; set; }` | `string` | The language of the explanation. Empty writes it in the language of the question. |
| `string LastError { get; }` | `string` | Public, read only. The running state, the layout of the last answer, its explanation and the last error. |
| `string LastExplanation { get; }` | `string` | Public, read only. The running state, the layout of the last answer, its explanation and the last error. |
| `TsgcPivotAILayout LastLayout { get; }` | [TsgcPivotAILayout](../types/TsgcPivotAILayout.md) | Public, read only. The running state, the layout of the last answer, its explanation and the last error. |
| `int MaxSampleValues { get; set; }` | `int` | Send a few values of the text, integer, date and boolean fields (True by default), at most MaxSampleValues, 0..5, 3 by default. |
| `TsgcUINotifyEvent OnApplied { get; set; }` | [TsgcUINotifyEvent](../types/TsgcUINotifyEvent.md) | The layout was applied. |
| `TsgcPivotAIBeforeAskEvent OnBeforeAsk { get; set; }` | [TsgcPivotAIBeforeAskEvent](../types/TsgcPivotAIBeforeAskEvent.md) | Before the request: change aPrompt or set aAllow to False. |
| `TsgcPivotAIErrorEvent OnError { get; set; }` | [TsgcPivotAIErrorEvent](../types/TsgcPivotAIErrorEvent.md) | Nothing was applied: no provider, no engine, a provider error or an answer with no usable field. |
| `TsgcPivotAILayoutEvent OnLayout { get; set; }` | [TsgcPivotAILayoutEvent](../types/TsgcPivotAILayoutEvent.md) | The validated layout before it is applied: inspect or edit it, or set aAccept to False. |
| `object PivotGrid { get; set; }` | `object` | A TsgcVCLPivotGrid, a TsgcFMXPivotGrid or any component that implements IsgcPivotEngineHost. |
| `TsgcUIAIProvider Provider { get; set; }` | [TsgcUIAIProvider](../types/TsgcUIAIProvider.md) | The AI provider that answers. |
| `bool ReplaceLayout { get; set; }` | `bool` | True, the default, asks for a new layout. False also sends the current layout, so the question can change it. |
| `bool SendSampleValues { get; set; }` | `bool` | Send a few values of the text, integer, date and boolean fields (True by default), at most MaxSampleValues, 0..5, 3 by default. |
| `object TargetControl { get; }` | `object` | |

## Events

| Event | Handler | Description |
| --- | --- | --- |
| `OnQueryStateChanged` | [TsgcUIAIQueryStateEvent](../types/TsgcUIAIQueryStateEvent.md) | |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `bool Ask(string aQuestion)` | `bool` | Asks, validates and applies in the main thread. True when a layout was applied. |
| `Task<bool> AskAsync(string aQuestion)` | `Task<bool>` | The provider runs in a worker thread; the answer is validated and applied in the main thread. False when Busy. |
| `Task<bool> AskAsync(string aQuestion, CancellationToken aToken)` | `Task<bool>` | The provider runs in a worker thread; the answer is validated and applied in the main thread. False when Busy. |
| `string BuildPrompt(string aQuestion)` | `string` | The user message the provider receives. |
| `void Cancel()` | `void` | Cancels the running question. |
| `void Dispose()` | `void` | |
| `void GetFieldCatalog(IList<string> aList)` | `void` | |
| `void GetSuggestions(IList<string> aList)` | `void` | |
| `TsgcPivotEngine ResolveEngine()` | [TsgcPivotEngine](../types/TsgcPivotEngine.md) | Engine when assigned, else the engine of PivotGrid. |
| `void Undo()` | `void` | Restores the layout from before the last applied answer, one level. Not available in the Community edition. |
| `bool ValidateLayoutJSON(string aJSON, TsgcPivotAILayout aLayout)` | `bool` | Validates an answer or a stored layout against the fields of the engine. |

