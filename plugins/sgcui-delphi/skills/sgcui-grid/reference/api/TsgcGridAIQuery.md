# TsgcGridAIQuery

unit: sgcGridWS_AI

Add `sgcGridWS_AI` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

Turns a plain-language question into filters, sorts and highlights of a grid, in the unit sgcGridWS_AI. The question is resolved by the TsgcHTMLAIAssistant of sgcWebSockets: an LLM when the Assistant has a provider, else its rule-based parser, which understands questions such as price greater than 100, sort by volume descending and highlight change less than 0. The answer is checked against the columns of the grid before anything is applied.

This feature is part of the sgcGridWS bridge: the units need the sgcWebSockets sources or packages, and the Community edition does not include it.

For new code, use TsgcGridAI of the sgcGrid package: the same filters, sorts and highlights through the AI provider of your choice, in every edition, with AskAsync, Cancel, Undo and an AI query bar. TsgcGridAIQuery stays for applications that already use a TsgcHTMLAIAssistant.

### Example

```pascal
uses
  Windows, SysUtils, Classes, Forms,
  sgcWebSocket, sgcWebSocket_Protocols, sgcHTTP, sgcHTML_AI,
  sgcGrid_Columns, sgcGrid_VCL, sgcGridWS_Source, sgcGridWS_Source_WebSocket,
  sgcGridWS_Source_MQTT, sgcGridWS_Source_SSE, sgcGridWS_AI;

function AskGrid(Grid: TsgcVCLGrid): string;
var
  oQuery: TsgcGridAIQuery;
begin
  oQuery := TsgcGridAIQuery.Create(Grid.Owner);
  oQuery.Grid := Grid;
  // no Assistant: the rule-based parser answers, no network, no API key
  if oQuery.Ask('price greater than 100 sort by volume descending ' +
    'highlight change less than 0') then
    Result := oQuery.LastExplanation
  else
    Result := 'not understood';
  // later: remove the filter, the sort and the highlight
  oQuery.Reset;
end;
```

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `GridData: TsgcGridData` | [TsgcGridData](../types/TsgcGridData.md) | `__property TsgcGridData * GridData;` | A data to query instead of a grid. Public; wins over Grid. |
| `Active: Boolean` | `Boolean` | `__property bool Active;` | True by default. |
| `Assistant: TsgcHTMLAIAssistant` | `TsgcHTMLAIAssistant` | `__property TsgcHTMLAIAssistant * Assistant;` | The assistant that answers. Nil uses the rule-based parser, with no network and no API key. |
| `Grid: TComponent` | `TComponent` | `__property TComponent * Grid;` | The grid to query. See IsgcGridDataHost. |

## Events

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `OnApplied: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnApplied;` | An answer was applied. |
| `OnError: TsgcGridAIErrorEvent` | [TsgcGridAIErrorEvent](../types/TsgcGridAIErrorEvent.md) | `__property TsgcGridAIErrorEvent OnError;` | The question could not be answered or applied. |

## Methods

Delphi

```pascal
function ResolveGridData: TsgcGridData;
function Ask(const aQuestion: string): Boolean;
procedure Reset;
function LastExplanation: string;
```

C++Builder

```cpp
TsgcGridData * __fastcall ResolveGridData();
bool __fastcall Ask(const UnicodeString aQuestion);
void __fastcall Reset();
UnicodeString __fastcall LastExplanation();
```

| Methods | Description |
| --- | --- |
| `Ask` | Removes what the previous Ask applied, then applies the answer. Synchronous; call it from the main thread. |
| `Reset` | Restores the previous OnFilterRow and the previous sort, and deletes only the format rules this component added. |
| `LastExplanation` | What was applied, and what was ignored. |

## Method details

### Ask

Removes what the previous Ask applied, then applies the answer. Synchronous; call it from the main thread.

```pascal
function Ask(const aQuestion: string): Boolean;
```

```cpp
bool __fastcall Ask(const UnicodeString aQuestion);
```

**Returns:** Boolean

### Reset

Restores the previous OnFilterRow and the previous sort, and deletes only the format rules this component added.

```pascal
procedure Reset;
```

```cpp
void __fastcall Reset();
```

### LastExplanation

What was applied, and what was ignored.

```pascal
function LastExplanation: string;
```

```cpp
UnicodeString __fastcall LastExplanation();
```

**Returns:** string

