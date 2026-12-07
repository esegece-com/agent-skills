# TsgcPivotGridAIQuery

namespace: esegece.sgcPivotGrid
assembly: esegece.sgcPivotGrid.sgcWebSockets
host: none (model, shared by every host)
delphi: TsgcPivotGridAIQuery (unit sgcPivotGridWS_AI)

Add `using esegece.sgcPivotGrid;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcPivotGridWS_AI

**Package:** sgcPivotGridWS (Delphi) and sgcPivotGridWSC (C++Builder), the sgcWebSockets bridge of sgcPivotGrid. Registered edition, on every platform where the TsgcAIChat of sgcWebSockets is available.

**TsgcPivotGridAIQuery** is a non visual component that turns a question in plain language, such as top 3 countries by sales, into the layout of a pivot. It sends the question and a catalog of the source fields to an AI provider through a **TsgcAIChat** of sgcWebSockets, validates the JSON answer against the fields of the engine and applies it in one recalculation. The source rows are never sent. See Ask your pivot for what is sent, how the answer is validated and the asynchronous mode.

TsgcPivotGridAIQuery is a subclass of TsgcPivotGridAI, the provider neutral engine of the sgcPivotGrid package, and adds only the Chat property. When **Provider** is assigned it wins and Chat is not used. Code that uses only the unit sgcPivotGridWS_AI still compiles, because the unit re-exports the moved types and constants.

Drop a TsgcAIChat and a TsgcPivotGridAIQuery from the **SGC PivotGrid** palette page, set Chat and PivotGrid, and call Ask. The provider, the model and the API key are properties of the chat: Provider, ChatOptions.Model and ChatOptions.ApiKey.

### TsgcPivotAILayout

The layout of an answer, after validation. OnLayout receives it and LastLayout keeps the applied one.

| Member | Description |
| --- | --- |
| Rows, Columns | The axis fields in order: FieldName and Grouping (TsgcPivotDateGrouping). |
| Data | The data fields in order: FieldName and Aggregation (TsgcPivotAggregation). The index of an entry is the measure index that filters, sorts and Top N refer to. |
| Filters | Kind `pafMembers` (Members, Exclude), `pafLabel` (FilterOperator, Value, Value2) or `pafValue` (FilterOperator, NumValue, NumValue2, Measure). |
| Sorts | FieldName, SortBy, SortOrder and Measure. |
| TopN | FieldName, Count, Measure and Others. |
| Explanation | The explanation of the provider, cleaned. |
| Clear, IsEmpty, Assign | Empty the layout, test for no row, column and data entry, copy another layout. |
| ToJSON | The layout as one compact JSON object in the shape of the schema, so a stored layout validates again. |
| ToText | A one line summary of the layout, for a status bar. |

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `bool Active { get; set; }` | `bool` | When False, Ask and AskAsync return False and do nothing. True by default. |
| `bool Busy { get; }` | `bool` | Public, read only. True while an AskAsync request runs. |
| `bool CanUndo { get; }` | `bool` | |
| `TsgcAI_Chat Chat { get; set; }` | `TsgcAI_Chat` | The chat that talks to the provider: a TsgcAIChat or any descendant of TsgcAI_Chat. Without a chat or a Provider, Ask fires OnError. |
| `TsgcPivotEngine Engine { get; set; }` | [TsgcPivotEngine](../types/TsgcPivotEngine.md) | Public. An engine to use without a grid, for example on a server. It wins over PivotGrid. |
| `string Language { get; set; }` | `string` | The language of the explanation, for example `Spanish`. Empty, the default, writes it in the language of the question. |
| `string LastError { get; }` | `string` | |
| `string LastExplanation { get; }` | `string` | Public. The explanation of the last applied answer, a short sentence for a status bar. |
| `TsgcPivotAILayout LastLayout { get; }` | [TsgcPivotAILayout](../types/TsgcPivotAILayout.md) | Public. The layout applied by the last answer. It is empty after Undo. |
| `int MaxSampleValues { get; set; }` | `int` | The number of sample values per field, clamped to 0..5. 3 by default. |
| `TsgcUINotifyEvent OnApplied { get; set; }` | [TsgcUINotifyEvent](../types/TsgcUINotifyEvent.md) | Fires after the layout was applied. LastLayout and LastExplanation hold the answer. |
| `TsgcPivotAIBeforeAskEvent OnBeforeAsk { get; set; }` | [TsgcPivotAIBeforeAskEvent](../types/TsgcPivotAIBeforeAskEvent.md) | `(Sender; var aPrompt: string; var aAllow: Boolean)`. Fires in the main thread before the request with the user message. Change aPrompt to add your own instructions, or set aAllow to False to cancel the question in silence. |
| `TsgcPivotAIErrorEvent OnError { get; set; }` | [TsgcPivotAIErrorEvent](../types/TsgcPivotAIErrorEvent.md) | `(Sender; const aError: string)`. Fires when nothing was applied: no chat, no engine, an empty question, a request that is still running, a provider error, an answer with no JSON object, or an answer with no usable row, column or data field. The layout stays as it was. |
| `TsgcPivotAILayoutEvent OnLayout { get; set; }` | [TsgcPivotAILayoutEvent](../types/TsgcPivotAILayoutEvent.md) | `(Sender; aLayout: TsgcPivotAILayout; var aAccept: Boolean)`. Fires with the validated layout before it is applied. Inspect or edit aLayout, or set aAccept to False to keep the current layout. |
| `object PivotGrid { get; set; }` | `object` | The pivot grid whose layout is changed: a TsgcVCLPivotGrid, a TsgcFMXPivotGrid or any component that implements IsgcPivotEngineHost. |
| `TsgcUIAIProvider Provider { get; set; }` | [TsgcUIAIProvider](../types/TsgcUIAIProvider.md) | Inherited from TsgcPivotGridAI. When assigned, it answers instead of Chat. See AI Providers. |
| `bool ReplaceLayout { get; set; }` | `bool` | True, the default, asks for a new layout. False also sends the current layout, so a question such as add the channel to the columns changes it. The answer is the complete new layout in both cases. |
| `bool SendSampleValues { get; set; }` | `bool` | Sends a few values of every text, integer, date and boolean field with the catalog, so the provider can match the members of a question such as online sales. True by default. |
| `object TargetControl { get; }` | `object` | |

## Events

| Event | Handler | Description |
| --- | --- | --- |
| `OnQueryStateChanged` | [TsgcUIAIQueryStateEvent](../types/TsgcUIAIQueryStateEvent.md) | |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `bool Ask(string aQuestion)` | `bool` | Asks the provider, validates the answer and applies it. Synchronous, main thread only. True when a layout was applied. |
| `Task<bool> AskAsync(string aQuestion)` | `Task<bool>` | The same with the request in a worker thread. The answer is validated and applied in the main thread, then OnApplied or OnError fires. False when Busy or when the request did not start. |
| `Task<bool> AskAsync(string aQuestion, CancellationToken aToken)` | `Task<bool>` | The same with the request in a worker thread. The answer is validated and applied in the main thread, then OnApplied or OnError fires. False when Busy or when the request did not start. |
| `string BuildPrompt(string aQuestion)` | `string` | The user message that Ask sends for aQuestion: the question, the language line and the field catalog. Empty when there is no engine. Use it to show the user what leaves the application. |
| `void Cancel()` | `void` | |
| `void Dispose()` | `void` | |
| `void GetFieldCatalog(IList<string> aList)` | `void` | |
| `void GetSuggestions(IList<string> aList)` | `void` | |
| `TsgcPivotEngine ResolveEngine()` | [TsgcPivotEngine](../types/TsgcPivotEngine.md) | Engine when assigned, else the engine of PivotGrid, else nil. |
| `void Undo()` | `void` | Restores the layout from before the last applied answer. Only one level is kept. |
| `bool ValidateLayoutJSON(string aJSON, TsgcPivotAILayout aLayout)` | `bool` | Extracts, parses and validates an answer or a stored layout against the fields of the engine into aLayout. False, with aLayout empty, when no JSON object is found or no row, column or data field is left. |

