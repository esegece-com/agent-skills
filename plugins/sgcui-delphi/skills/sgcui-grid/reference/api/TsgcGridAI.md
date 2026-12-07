# TsgcGridAI

unit: sgcGrid_AI

Add `sgcGrid_AI` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcGrid_AI

**Package:** sgcGrid, framework neutral, so it serves TsgcVCLGrid and TsgcFMXGrid and also runs on Linux64. Every edition, Community included.

**TsgcGridAI** turns a question in plain language into filters, sorts and highlights of a grid. It asks the AI provider of your choice, or answers with its rule parser when no provider is assigned, which understands questions such as *price greater than 100*, *sort by volume descending* and *highlight change less than 0*. The answer is validated against the columns of the grid before anything is applied, and unknown columns and operators are refused. It implements IsgcUIAIQueryTarget, so an AI query bar can be linked to it. Only the question and a field catalog leave the application: the name, the caption and the type of every field and, when SendSampleValues is True, a few sample values. Row data is never sent.

### How the Answer Is Applied

- Filters are combined with AND through OnFilterRow of the data. A handler you assigned is kept and called first.
- Sorts replace the SortOrder and SortIndex of the columns.
- Highlights are added to the FormatRules of the grid with ApplyToRow, in one of eight styles.
- Group by and row limits are not grid operations: they are ignored and reported in LastExplanation.

Descendants can override BuildFields (the field catalog), DoAskProvider (the only method that talks to the provider) and DoApply.

### Example

```pascal
uses
  Classes, SysUtils,
  sgcGrid_VCL, sgcGrid_AI;

function AskGrid(aGrid: TsgcVCLGrid): string;
var
  oGridAI: TsgcGridAI;
begin
  oGridAI := TsgcGridAI.Create(aGrid.Owner);
  oGridAI.Grid := aGrid;
  // no Provider: the rule parser answers, no network and no API key
  if oGridAI.Ask('price greater than 100 sort by volume descending ' +
    'highlight change less than 0') then
    Result := oGridAI.LastExplanation
  else
    Result := oGridAI.LastError;
  // later: Undo restores the state before this Ask, Reset removes every
  // filter, sort and highlight the component added
end;
```

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `GridData: TsgcGridData` | [TsgcGridData](../types/TsgcGridData.md) | `__property TsgcGridData * GridData;` | Public. A data to query instead of a grid; it wins over Grid. |
| `Busy: Boolean (read-only)` | `Boolean` | `__property bool Busy /* read-only */;` | Public, read only. The running state, the operations of the last applied answer, its explanation and the last error. |
| `LastOps: TsgcGridAIOps (read-only)` | [TsgcGridAIOps](../types/TsgcGridAIOps.md) | `__property TsgcGridAIOps * LastOps /* read-only */;` | Public, read only. The running state, the operations of the last applied answer, its explanation and the last error. |
| `LastExplanation: string (read-only)` | `string` | `__property UnicodeString LastExplanation /* read-only */;` | Public, read only. The running state, the operations of the last applied answer, its explanation and the last error. |
| `LastError: string (read-only)` | `string` | `__property UnicodeString LastError /* read-only */;` | Public, read only. The running state, the operations of the last applied answer, its explanation and the last error. |
| `Active: Boolean` | `Boolean` | `__property bool Active;` | When False, Ask returns False and nothing is sent. True by default. |
| `Provider: TsgcUIAIProvider` | [TsgcUIAIProvider](../types/TsgcUIAIProvider.md) | `__property TsgcUIAIProvider * Provider;` | The AI provider. Nil uses the rule parser, with no network and no API key. |
| `Grid: TComponent` | `TComponent` | `__property TComponent * Grid;` | The grid to query: a TsgcVCLGrid, a TsgcFMXGrid or any IsgcGridDataHost. |
| `UseRuleBasedFallback: Boolean` | `Boolean` | `__property bool UseRuleBasedFallback;` | The rule parser also answers after a failed provider call. True by default. |
| `SendSampleValues: Boolean` | `Boolean` | `__property bool SendSampleValues;` | Send a few values of every column with the catalog (True by default), at most MaxSampleValues per column, 0..3, 3 by default. |
| `MaxSampleValues: Integer` | `Integer` | `__property int MaxSampleValues;` | Send a few values of every column with the catalog (True by default), at most MaxSampleValues per column, 0..3, 3 by default. |
| `Language: string` | `string` | `__property UnicodeString Language;` | The language of the explanation. Empty writes it in the language of the question. |

## Events

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `OnBeforeAsk: TsgcUIAIBeforeAskEvent` | [TsgcUIAIBeforeAskEvent](../types/TsgcUIAIBeforeAskEvent.md) | `__property TsgcUIAIBeforeAskEvent OnBeforeAsk;` | Before a provider call: change aPrompt or set aAllow to False. Not called when the rule parser answers, since nothing is sent. |
| `OnApplied: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnApplied;` | The answer was applied. LastExplanation describes it. |
| `OnError: TsgcUIAIErrorEvent` | [TsgcUIAIErrorEvent](../types/TsgcUIAIErrorEvent.md) | `__property TsgcUIAIErrorEvent OnError;` | Nothing was applied: no grid, an empty question, a provider error or an answer that does not fit the columns. |

## Methods

Delphi

```pascal
function ResolveGridData: TsgcGridData;
function BuildPrompt(const aQuestion: string): string;
function Ask(const aQuestion: string): Boolean;
function AskAsync(const aQuestion: string): Boolean;
procedure Cancel;
procedure Undo;
function CanUndo: Boolean;
procedure Reset;
function GetBusy: Boolean;
function GetLastExplanation: string;
function GetLastError: string;
procedure GetSuggestions(aList: TStrings);
procedure GetFieldCatalog(aList: TStrings);
function GetTargetControl: TComponent;
procedure AddObserver(aObserver: TComponent);
procedure RemoveObserver(aObserver: TComponent);
```

C++Builder

```cpp
TsgcGridData * __fastcall ResolveGridData();
UnicodeString __fastcall BuildPrompt(const UnicodeString aQuestion);
bool __fastcall Ask(const UnicodeString aQuestion);
bool __fastcall AskAsync(const UnicodeString aQuestion);
void __fastcall Cancel();
void __fastcall Undo();
bool __fastcall CanUndo();
void __fastcall Reset();
bool __fastcall GetBusy();
UnicodeString __fastcall GetLastExplanation();
UnicodeString __fastcall GetLastError();
void __fastcall GetSuggestions(TStrings * aList);
void __fastcall GetFieldCatalog(TStrings * aList);
TComponent * __fastcall GetTargetControl();
void __fastcall AddObserver(TComponent * aObserver);
void __fastcall RemoveObserver(TComponent * aObserver);
```

| Methods | Description |
| --- | --- |
| `ResolveGridData` | GridData when assigned, else the data of Grid. |
| `BuildPrompt` | The user message that a provider receives, to show what leaves the application. |
| `Ask` | Asks and applies in the calling thread. True when the answer was applied. |
| `AskAsync` | The provider runs in a worker thread and the answer is applied in the main thread. False when a question is already running. |
| `Cancel` | Cancels the running question; a late answer is dropped. |
| `Undo` | Restores the state from before the last applied answer, one level. |
| `CanUndo` | Restores the state from before the last applied answer, one level. |
| `Reset` | Removes every filter, sort and highlight the component added, and restores the previous filter handler and sort. |

## Method details

### ResolveGridData

GridData when assigned, else the data of Grid.

```pascal
function ResolveGridData: TsgcGridData;
```

```cpp
TsgcGridData * __fastcall ResolveGridData();
```

**Returns:** TsgcGridData

### BuildPrompt

The user message that a provider receives, to show what leaves the application.

```pascal
function BuildPrompt(const aQuestion: string): string;
```

```cpp
UnicodeString __fastcall BuildPrompt(const UnicodeString aQuestion);
```

**Returns:** string

### Ask

Asks and applies in the calling thread. True when the answer was applied.

```pascal
function Ask(const aQuestion: string): Boolean;
```

```cpp
bool __fastcall Ask(const UnicodeString aQuestion);
```

**Returns:** Boolean

### AskAsync

The provider runs in a worker thread and the answer is applied in the main thread. False when a question is already running.

```pascal
function AskAsync(const aQuestion: string): Boolean;
```

```cpp
bool __fastcall AskAsync(const UnicodeString aQuestion);
```

**Returns:** Boolean

### Cancel

Cancels the running question; a late answer is dropped.

```pascal
procedure Cancel;
```

```cpp
void __fastcall Cancel();
```

### Undo

Restores the state from before the last applied answer, one level.

```pascal
procedure Undo;
```

```cpp
void __fastcall Undo();
```

### CanUndo

Restores the state from before the last applied answer, one level.

```pascal
function CanUndo: Boolean;
```

```cpp
bool __fastcall CanUndo();
```

### Reset

Removes every filter, sort and highlight the component added, and restores the previous filter handler and sort.

```pascal
procedure Reset;
```

```cpp
void __fastcall Reset();
```

