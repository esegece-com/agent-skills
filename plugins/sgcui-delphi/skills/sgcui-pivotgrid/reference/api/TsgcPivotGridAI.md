# TsgcPivotGridAI

unit: sgcPivotGrid_AI

Add `sgcPivotGrid_AI` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcPivotGrid_AI

**Package:** sgcPivotGrid, framework neutral, so it serves TsgcVCLPivotGrid and TsgcFMXPivotGrid and also runs on Linux64. Every edition, Community included, except Undo: it uses the layout support of sgcPivotGrid_Layout, which the Community edition does not compile (SGC_PIVOTGRID_ADVANCED), the same as the old bridge.

**TsgcPivotGridAI** turns a question in plain language, such as *sales by region and quarter*, into the layout of a pivot. It sends the question and the field catalog to the AI provider of your choice, validates the JSON answer against the fields of the engine and applies it in one recalculation. The source rows are never sent. The pivot has no rule parser, so a provider is required: without one, Ask fires OnError with "No AI provider is assigned.". It implements IsgcUIAIQueryTarget, so an AI query bar can be linked to it, and its suggestions are built from the field captions.

The sgcWebSockets bridge TsgcPivotGridAIQuery is a subclass that adds the Chat property.

### Example

```pascal
uses
  Classes,
  sgcUICore_AI, sgcPivotGrid_VCL, sgcPivotGrid_AI;

function AskPivot(aPivot: TsgcVCLPivotGrid;
  aProvider: TsgcUIAIProvider): Boolean;
var
  oPivotAI: TsgcPivotGridAI;
begin
  oPivotAI := TsgcPivotGridAI.Create(aPivot.Owner);
  oPivotAI.PivotGrid := aPivot;
  // the pivot has no rule parser: it needs a provider
  oPivotAI.Provider := aProvider;
  // the request runs in a worker thread; the layout is validated and
  // applied in the main thread, then OnApplied or OnError fires
  Result := oPivotAI.AskAsync('sales by region and quarter');
end;
```

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `Busy: Boolean (read-only)` | `Boolean` | `__property bool Busy /* read-only */;` | Public, read only. The running state, the layout of the last answer, its explanation and the last error. |
| `LastLayout: TsgcPivotAILayout (read-only)` | [TsgcPivotAILayout](../types/TsgcPivotAILayout.md) | `__property TsgcPivotAILayout * LastLayout /* read-only */;` | Public, read only. The running state, the layout of the last answer, its explanation and the last error. |
| `LastExplanation: string (read-only)` | `string` | `__property UnicodeString LastExplanation /* read-only */;` | Public, read only. The running state, the layout of the last answer, its explanation and the last error. |
| `LastError: string (read-only)` | `string` | `__property UnicodeString LastError /* read-only */;` | Public, read only. The running state, the layout of the last answer, its explanation and the last error. |
| `Engine: TsgcPivotEngine` | [TsgcPivotEngine](../types/TsgcPivotEngine.md) | `__property TsgcPivotEngine * Engine;` | Public. An engine to use without a grid; it wins over PivotGrid. |
| `Active: Boolean` | `Boolean` | `__property bool Active;` | When False, Ask and AskAsync return False and do nothing. True by default. |
| `Provider: TsgcUIAIProvider` | [TsgcUIAIProvider](../types/TsgcUIAIProvider.md) | `__property TsgcUIAIProvider * Provider;` | The AI provider that answers. |
| `PivotGrid: TComponent` | `TComponent` | `__property TComponent * PivotGrid;` | A TsgcVCLPivotGrid, a TsgcFMXPivotGrid or any component that implements IsgcPivotEngineHost. |
| `SendSampleValues: Boolean` | `Boolean` | `__property bool SendSampleValues;` | Send a few values of the text, integer, date and boolean fields (True by default), at most MaxSampleValues, 0..5, 3 by default. |
| `MaxSampleValues: Integer` | `Integer` | `__property int MaxSampleValues;` | Send a few values of the text, integer, date and boolean fields (True by default), at most MaxSampleValues, 0..5, 3 by default. |
| `Language: string` | `string` | `__property UnicodeString Language;` | The language of the explanation. Empty writes it in the language of the question. |
| `ReplaceLayout: Boolean` | `Boolean` | `__property bool ReplaceLayout;` | True, the default, asks for a new layout. False also sends the current layout, so the question can change it. |

## Events

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `OnBeforeAsk: TsgcPivotAIBeforeAskEvent` | [TsgcPivotAIBeforeAskEvent](../types/TsgcPivotAIBeforeAskEvent.md) | `__property TsgcPivotAIBeforeAskEvent OnBeforeAsk;` | Before the request: change aPrompt or set aAllow to False. |
| `OnLayout: TsgcPivotAILayoutEvent` | [TsgcPivotAILayoutEvent](../types/TsgcPivotAILayoutEvent.md) | `__property TsgcPivotAILayoutEvent OnLayout;` | The validated layout before it is applied: inspect or edit it, or set aAccept to False. |
| `OnApplied: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnApplied;` | The layout was applied. |
| `OnError: TsgcPivotAIErrorEvent` | [TsgcPivotAIErrorEvent](../types/TsgcPivotAIErrorEvent.md) | `__property TsgcPivotAIErrorEvent OnError;` | Nothing was applied: no provider, no engine, a provider error or an answer with no usable field. |

## Methods

Delphi

```pascal
function ResolveEngine: TsgcPivotEngine;
function BuildPrompt(const aQuestion: string): string;
function ValidateLayoutJSON(const aJSON: string; aLayout: TsgcPivotAILayout): Boolean;
function Ask(const aQuestion: string): Boolean;
function AskAsync(const aQuestion: string): Boolean;
procedure Cancel;
procedure Undo;
function CanUndo: Boolean;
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
TsgcPivotEngine * __fastcall ResolveEngine();
UnicodeString __fastcall BuildPrompt(const UnicodeString aQuestion);
bool __fastcall ValidateLayoutJSON(const UnicodeString aJSON, TsgcPivotAILayout * aLayout);
bool __fastcall Ask(const UnicodeString aQuestion);
bool __fastcall AskAsync(const UnicodeString aQuestion);
void __fastcall Cancel();
void __fastcall Undo();
bool __fastcall CanUndo();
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
| `ResolveEngine` | Engine when assigned, else the engine of PivotGrid. |
| `BuildPrompt` | The user message the provider receives. |
| `ValidateLayoutJSON` | Validates an answer or a stored layout against the fields of the engine. |
| `Ask` | Asks, validates and applies in the main thread. True when a layout was applied. |
| `AskAsync` | The provider runs in a worker thread; the answer is validated and applied in the main thread. False when Busy. |
| `Cancel` | Cancels the running question. |
| `Undo` | Restores the layout from before the last applied answer, one level. Not available in the Community edition. |
| `CanUndo` | Restores the layout from before the last applied answer, one level. Not available in the Community edition. |

## Method details

### ResolveEngine

Engine when assigned, else the engine of PivotGrid.

```pascal
function ResolveEngine: TsgcPivotEngine;
```

```cpp
TsgcPivotEngine * __fastcall ResolveEngine();
```

**Returns:** TsgcPivotEngine

### BuildPrompt

The user message the provider receives.

```pascal
function BuildPrompt(const aQuestion: string): string;
```

```cpp
UnicodeString __fastcall BuildPrompt(const UnicodeString aQuestion);
```

**Returns:** string

### ValidateLayoutJSON

Validates an answer or a stored layout against the fields of the engine.

```pascal
function ValidateLayoutJSON(const aJSON: string; aLayout: TsgcPivotAILayout): Boolean;
```

```cpp
bool __fastcall ValidateLayoutJSON(const UnicodeString aJSON, TsgcPivotAILayout * aLayout);
```

**Returns:** Boolean

### Ask

Asks, validates and applies in the main thread. True when a layout was applied.

```pascal
function Ask(const aQuestion: string): Boolean;
```

```cpp
bool __fastcall Ask(const UnicodeString aQuestion);
```

**Returns:** Boolean

### AskAsync

The provider runs in a worker thread; the answer is validated and applied in the main thread. False when Busy.

```pascal
function AskAsync(const aQuestion: string): Boolean;
```

```cpp
bool __fastcall AskAsync(const UnicodeString aQuestion);
```

**Returns:** Boolean

### Cancel

Cancels the running question.

```pascal
procedure Cancel;
```

```cpp
void __fastcall Cancel();
```

### Undo

Restores the layout from before the last applied answer, one level. Not available in the Community edition.

```pascal
procedure Undo;
```

```cpp
void __fastcall Undo();
```

### CanUndo

Restores the layout from before the last applied answer, one level. Not available in the Community edition.

```pascal
function CanUndo: Boolean;
```

```cpp
bool __fastcall CanUndo();
```

