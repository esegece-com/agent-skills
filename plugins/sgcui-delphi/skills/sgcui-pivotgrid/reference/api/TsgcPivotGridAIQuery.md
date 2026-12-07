# TsgcPivotGridAIQuery

unit: sgcPivotGridWS_AI

Add `sgcPivotGridWS_AI` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcPivotGridWS_AI

**Package:** sgcPivotGridWS (Delphi) and sgcPivotGridWSC (C++Builder), the sgcWebSockets bridge of sgcPivotGrid. Registered edition, on every platform where the TsgcAIChat of sgcWebSockets is available.

**TsgcPivotGridAIQuery** is a non visual component that turns a question in plain language, such as *top 3 countries by sales*, into the layout of a pivot. It sends the question and a catalog of the source fields to an AI provider through a **TsgcAIChat** of sgcWebSockets, validates the JSON answer against the fields of the engine and applies it in one recalculation. The source rows are never sent. See Ask your pivot for what is sent, how the answer is validated and the asynchronous mode.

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

### Example

A helper that owns the chat and the query, asks synchronously and refuses a layout with more than two row fields:

```pascal
uses
  SysUtils, Classes,
  sgcAI, sgcAI_Chat, sgcPivotGrid_VCL, sgcPivotGridWS_AI;

type
  TPivotAssistant = class(TComponent)
  private
    FChat: TsgcAIChat;
    FQuery: TsgcPivotGridAIQuery;
    FLog: TStrings;
    procedure QueryLayout(Sender: TObject; aLayout: TsgcPivotAILayout;
      var aAccept: Boolean);
    procedure QueryApplied(Sender: TObject);
    procedure QueryError(Sender: TObject; const aError: string);
  public
    procedure Setup(aGrid: TsgcVCLPivotGrid; const aApiKey: string;
      aLog: TStrings);
    function Ask(const aQuestion: string): Boolean;
  end;

procedure TPivotAssistant.Setup(aGrid: TsgcVCLPivotGrid;
  const aApiKey: string; aLog: TStrings);
begin
  FLog := aLog;
  // the provider, the model and the key live on the chat
  FChat := TsgcAIChat.Create(Self);
  FChat.Provider := aicpOpenAI;
  FChat.ChatOptions.Model := 'gpt-6-luna';
  FChat.ChatOptions.ApiKey := aApiKey;

  FQuery := TsgcPivotGridAIQuery.Create(Self);
  FQuery.Chat := FChat;
  FQuery.PivotGrid := aGrid;
  FQuery.MaxSampleValues := 3;
  FQuery.OnLayout := QueryLayout;
  FQuery.OnApplied := QueryApplied;
  FQuery.OnError := QueryError;
end;

function TPivotAssistant.Ask(const aQuestion: string): Boolean;
begin
  // synchronous: ask, validate and apply, in the main thread
  Result := FQuery.Ask(aQuestion);
end;

procedure TPivotAssistant.QueryLayout(Sender: TObject;
  aLayout: TsgcPivotAILayout; var aAccept: Boolean);
begin
  // the validated layout, before it replaces the current one
  FLog.Add('Proposed: ' + aLayout.ToText);
  if aLayout.Rows.Count > 2 then
    aAccept := False;
end;

procedure TPivotAssistant.QueryApplied(Sender: TObject);
begin
  FLog.Add(FQuery.LastExplanation);
end;

procedure TPivotAssistant.QueryError(Sender: TObject; const aError: string);
begin
  // nothing was applied, the layout is the one from before the question
  FLog.Add('Not applied: ' + aError);
end;
```

C++Builder: The same helper in C++Builder:

```cpp
#include <System.Classes.hpp>
#include "sgcAI.hpp"
#include "sgcPivotGrid_VCL.hpp"
#include "sgcPivotGridWS_AI.hpp"

class TPivotAssistant : public TComponent
{
private:
  TsgcAIChat *FChat;
  TsgcPivotGridAIQuery *FQuery;
  TStrings *FLog;
  void __fastcall QueryLayout(TObject *Sender, TsgcPivotAILayout *aLayout,
    bool &aAccept);
  void __fastcall QueryApplied(TObject *Sender);
  void __fastcall QueryError(TObject *Sender, const String aError);
public:
  __fastcall TPivotAssistant(TComponent *AOwner) : TComponent(AOwner) {}
  void __fastcall Setup(TsgcVCLPivotGrid *aGrid, const String aApiKey,
    TStrings *aLog);
  bool __fastcall Ask(const String aQuestion);
};

void __fastcall TPivotAssistant::Setup(TsgcVCLPivotGrid *aGrid,
  const String aApiKey, TStrings *aLog)
{
  FLog = aLog;
  // the provider, the model and the key live on the chat
  FChat = new TsgcAIChat(this);
  FChat->Provider = aicpOpenAI;
  FChat->ChatOptions->Model = "gpt-6-luna";
  FChat->ChatOptions->ApiKey = aApiKey;

  FQuery = new TsgcPivotGridAIQuery(this);
  FQuery->Chat = FChat;
  FQuery->PivotGrid = aGrid;
  FQuery->MaxSampleValues = 3;
  FQuery->OnLayout = QueryLayout;
  FQuery->OnApplied = QueryApplied;
  FQuery->OnError = QueryError;
}

bool __fastcall TPivotAssistant::Ask(const String aQuestion)
{
  // synchronous: ask, validate and apply, in the main thread
  return FQuery->Ask(aQuestion);
}

void __fastcall TPivotAssistant::QueryLayout(TObject *Sender,
  TsgcPivotAILayout *aLayout, bool &aAccept)
{
  // the validated layout, before it replaces the current one
  FLog->Add("Proposed: " + aLayout->ToText());
  if (aLayout->Rows->Count > 2)
    aAccept = false;
}

void __fastcall TPivotAssistant::QueryApplied(TObject *Sender)
{
  FLog->Add(FQuery->LastExplanation);
}

void __fastcall TPivotAssistant::QueryError(TObject *Sender,
  const String aError)
{
  // nothing was applied, the layout is the one from before the question
  FLog->Add("Not applied: " + aError);
}
```

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `Chat: TsgcAI_Chat` | `TsgcAI_Chat` | `__property TsgcAI_Chat * Chat;` | The chat that talks to the provider: a TsgcAIChat or any descendant of TsgcAI_Chat. Without a chat or a Provider, Ask fires OnError. |
| `Busy: Boolean (read-only)` | `Boolean` | `__property bool Busy /* read-only */;` | Public, read only. True while an AskAsync request runs. |
| `LastLayout: TsgcPivotAILayout (read-only)` | [TsgcPivotAILayout](../types/TsgcPivotAILayout.md) | `__property TsgcPivotAILayout * LastLayout /* read-only */;` | Public. The layout applied by the last answer. It is empty after Undo. |
| `LastExplanation: string (read-only)` | `string` | `__property UnicodeString LastExplanation /* read-only */;` | Public. The explanation of the last applied answer, a short sentence for a status bar. |
| `LastError: string (read-only)` | `string` | `__property UnicodeString LastError /* read-only */;` |  |
| `Engine: TsgcPivotEngine` | [TsgcPivotEngine](../types/TsgcPivotEngine.md) | `__property TsgcPivotEngine * Engine;` | Public. An engine to use without a grid, for example on a server. It wins over PivotGrid. |
| `Active: Boolean` | `Boolean` | `__property bool Active;` | When False, Ask and AskAsync return False and do nothing. True by default. |
| `Provider: TsgcUIAIProvider` | [TsgcUIAIProvider](../types/TsgcUIAIProvider.md) | `__property TsgcUIAIProvider * Provider;` | Inherited from TsgcPivotGridAI. When assigned, it answers instead of Chat. See AI Providers. |
| `PivotGrid: TComponent` | `TComponent` | `__property TComponent * PivotGrid;` | The pivot grid whose layout is changed: a TsgcVCLPivotGrid, a TsgcFMXPivotGrid or any component that implements IsgcPivotEngineHost. |
| `SendSampleValues: Boolean` | `Boolean` | `__property bool SendSampleValues;` | Sends a few values of every text, integer, date and boolean field with the catalog, so the provider can match the members of a question such as *online sales*. True by default. |
| `MaxSampleValues: Integer` | `Integer` | `__property int MaxSampleValues;` | The number of sample values per field, clamped to 0..5. 3 by default. |
| `Language: string` | `string` | `__property UnicodeString Language;` | The language of the explanation, for example `Spanish`. Empty, the default, writes it in the language of the question. |
| `ReplaceLayout: Boolean` | `Boolean` | `__property bool ReplaceLayout;` | True, the default, asks for a new layout. False also sends the current layout, so a question such as *add the channel to the columns* changes it. The answer is the complete new layout in both cases. |

## Events

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `OnBeforeAsk: TsgcPivotAIBeforeAskEvent` | [TsgcPivotAIBeforeAskEvent](../types/TsgcPivotAIBeforeAskEvent.md) | `__property TsgcPivotAIBeforeAskEvent OnBeforeAsk;` | `(Sender; var aPrompt: string; var aAllow: Boolean)`. Fires in the main thread before the request with the user message. Change aPrompt to add your own instructions, or set aAllow to False to cancel the question in silence. |
| `OnLayout: TsgcPivotAILayoutEvent` | [TsgcPivotAILayoutEvent](../types/TsgcPivotAILayoutEvent.md) | `__property TsgcPivotAILayoutEvent OnLayout;` | `(Sender; aLayout: TsgcPivotAILayout; var aAccept: Boolean)`. Fires with the validated layout before it is applied. Inspect or edit aLayout, or set aAccept to False to keep the current layout. |
| `OnApplied: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnApplied;` | Fires after the layout was applied. LastLayout and LastExplanation hold the answer. |
| `OnError: TsgcPivotAIErrorEvent` | [TsgcPivotAIErrorEvent](../types/TsgcPivotAIErrorEvent.md) | `__property TsgcPivotAIErrorEvent OnError;` | `(Sender; const aError: string)`. Fires when nothing was applied: no chat, no engine, an empty question, a request that is still running, a provider error, an answer with no JSON object, or an answer with no usable row, column or data field. The layout stays as it was. |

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
| `ResolveEngine` | Engine when assigned, else the engine of PivotGrid, else nil. |
| `BuildPrompt` | The user message that Ask sends for aQuestion: the question, the language line and the field catalog. Empty when there is no engine. Use it to show the user what leaves the application. |
| `ValidateLayoutJSON` | Extracts, parses and validates an answer or a stored layout against the fields of the engine into aLayout. False, with aLayout empty, when no JSON object is found or no row, column or data field is left. |
| `Ask` | Asks the provider, validates the answer and applies it. Synchronous, main thread only. True when a layout was applied. |
| `AskAsync` | The same with the request in a worker thread. The answer is validated and applied in the main thread, then OnApplied or OnError fires. False when Busy or when the request did not start. |
| `Undo` | Restores the layout from before the last applied answer. Only one level is kept. |

## Method details

### ResolveEngine

Engine when assigned, else the engine of PivotGrid, else nil.

```pascal
function ResolveEngine: TsgcPivotEngine;
```

```cpp
TsgcPivotEngine * __fastcall ResolveEngine();
```

**Returns:** TsgcPivotEngine

### BuildPrompt

The user message that Ask sends for aQuestion: the question, the language line and the field catalog. Empty when there is no engine. Use it to show the user what leaves the application.

```pascal
function BuildPrompt(const aQuestion: string): string;
```

```cpp
UnicodeString __fastcall BuildPrompt(const UnicodeString aQuestion);
```

**Returns:** string

### ValidateLayoutJSON

Extracts, parses and validates an answer or a stored layout against the fields of the engine into aLayout. False, with aLayout empty, when no JSON object is found or no row, column or data field is left.

```pascal
function ValidateLayoutJSON(const aJSON: string; aLayout: TsgcPivotAILayout): Boolean;
```

```cpp
bool __fastcall ValidateLayoutJSON(const UnicodeString aJSON, TsgcPivotAILayout * aLayout);
```

**Returns:** Boolean

### Ask

Asks the provider, validates the answer and applies it. Synchronous, main thread only. True when a layout was applied.

```pascal
function Ask(const aQuestion: string): Boolean;
```

```cpp
bool __fastcall Ask(const UnicodeString aQuestion);
```

**Returns:** Boolean

### AskAsync

The same with the request in a worker thread. The answer is validated and applied in the main thread, then OnApplied or OnError fires. False when Busy or when the request did not start.

```pascal
function AskAsync(const aQuestion: string): Boolean;
```

```cpp
bool __fastcall AskAsync(const UnicodeString aQuestion);
```

**Returns:** Boolean

### Undo

Restores the layout from before the last applied answer. Only one level is kept.

```pascal
procedure Undo;
```

```cpp
void __fastcall Undo();
```

