# TsgcGridAIQuery

namespace: esegece.sgcGrid
assembly: esegece.sgcGrid.sgcHTML
host: none (model, shared by every host)
delphi: TsgcGridAIQuery (unit sgcGridWS_AI)

Add `using esegece.sgcGrid;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Overview

Turns a plain-language question into filters, sorts and highlights of a grid, in the unit sgcGridWS_AI. The question is resolved by the TsgcHTMLAIAssistant of sgcWebSockets: an LLM when the Assistant has a provider, else its rule-based parser, which understands questions such as price greater than 100, sort by volume descending and highlight change less than 0. The answer is checked against the columns of the grid before anything is applied.

This feature is part of the sgcGridWS bridge: the units need the sgcWebSockets sources or packages, and the Community edition does not include it.

For new code, use TsgcGridAI of the sgcGrid package: the same filters, sorts and highlights through the AI provider of your choice, in every edition, with AskAsync, Cancel, Undo and an AI query bar. TsgcGridAIQuery stays for applications that already use a TsgcHTMLAIAssistant.

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `bool Active { get; set; }` | `bool` | True by default. |
| `TsgcHTMLAIAssistant Assistant { get; set; }` | `TsgcHTMLAIAssistant` | The assistant that answers. Nil uses the rule-based parser, with no network and no API key. |
| `object Grid { get; set; }` | `object` | The grid to query. See IsgcGridDataHost. |
| `TsgcGridData GridData { get; set; }` | [TsgcGridData](../types/TsgcGridData.md) | A data to query instead of a grid. Public; wins over Grid. |
| `TsgcUINotifyEvent OnApplied { get; set; }` | [TsgcUINotifyEvent](../types/TsgcUINotifyEvent.md) | An answer was applied. |
| `TsgcGridAIErrorEvent OnError { get; set; }` | [TsgcGridAIErrorEvent](../types/TsgcGridAIErrorEvent.md) | The question could not be answered or applied. |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `bool Ask(string aQuestion)` | `bool` | Removes what the previous Ask applied, then applies the answer. Synchronous; call it from the main thread. |
| `void Dispose()` | `void` | |
| `string LastExplanation()` | `string` | What was applied, and what was ignored. |
| `void Reset()` | `void` | Restores the previous OnFilterRow and the previous sort, and deletes only the format rules this component added. |
| `TsgcGridData ResolveGridData()` | [TsgcGridData](../types/TsgcGridData.md) | |

