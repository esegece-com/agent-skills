# TsgcGridAI

unit: sgcGrid_AI

Add `sgcGrid_AI` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `GridData: TsgcGridData` | [TsgcGridData](../types/TsgcGridData.md) | `__property TsgcGridData * GridData;` |
| `Busy: Boolean (read-only)` | `Boolean` | `__property bool Busy /* read-only */;` |
| `LastOps: TsgcGridAIOps (read-only)` | [TsgcGridAIOps](../types/TsgcGridAIOps.md) | `__property TsgcGridAIOps * LastOps /* read-only */;` |
| `LastExplanation: string (read-only)` | `string` | `__property UnicodeString LastExplanation /* read-only */;` |
| `LastError: string (read-only)` | `string` | `__property UnicodeString LastError /* read-only */;` |
| `Active: Boolean` | `Boolean` | `__property bool Active;` |
| `Provider: TsgcUIAIProvider` | [TsgcUIAIProvider](../types/TsgcUIAIProvider.md) | `__property TsgcUIAIProvider * Provider;` |
| `Grid: TComponent` | `TComponent` | `__property TComponent * Grid;` |
| `UseRuleBasedFallback: Boolean` | `Boolean` | `__property bool UseRuleBasedFallback;` |
| `SendSampleValues: Boolean` | `Boolean` | `__property bool SendSampleValues;` |
| `MaxSampleValues: Integer` | `Integer` | `__property int MaxSampleValues;` |
| `Language: string` | `string` | `__property UnicodeString Language;` |

## Events

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `OnBeforeAsk: TsgcUIAIBeforeAskEvent` | [TsgcUIAIBeforeAskEvent](../types/TsgcUIAIBeforeAskEvent.md) | `__property TsgcUIAIBeforeAskEvent OnBeforeAsk;` |
| `OnApplied: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnApplied;` |
| `OnError: TsgcUIAIErrorEvent` | [TsgcUIAIErrorEvent](../types/TsgcUIAIErrorEvent.md) | `__property TsgcUIAIErrorEvent OnError;` |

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

