# TsgcPivotGridAIQuery

unit: sgcPivotGridWS_AI

Add `sgcPivotGridWS_AI` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `Chat: TsgcAI_Chat` | `TsgcAI_Chat` | `__property TsgcAI_Chat * Chat;` |
| `Busy: Boolean (read-only)` | `Boolean` | `__property bool Busy /* read-only */;` |
| `LastLayout: TsgcPivotAILayout (read-only)` | [TsgcPivotAILayout](../types/TsgcPivotAILayout.md) | `__property TsgcPivotAILayout * LastLayout /* read-only */;` |
| `LastExplanation: string (read-only)` | `string` | `__property UnicodeString LastExplanation /* read-only */;` |
| `LastError: string (read-only)` | `string` | `__property UnicodeString LastError /* read-only */;` |
| `Engine: TsgcPivotEngine` | [TsgcPivotEngine](../types/TsgcPivotEngine.md) | `__property TsgcPivotEngine * Engine;` |
| `Active: Boolean` | `Boolean` | `__property bool Active;` |
| `Provider: TsgcUIAIProvider` | [TsgcUIAIProvider](../types/TsgcUIAIProvider.md) | `__property TsgcUIAIProvider * Provider;` |
| `PivotGrid: TComponent` | `TComponent` | `__property TComponent * PivotGrid;` |
| `SendSampleValues: Boolean` | `Boolean` | `__property bool SendSampleValues;` |
| `MaxSampleValues: Integer` | `Integer` | `__property int MaxSampleValues;` |
| `Language: string` | `string` | `__property UnicodeString Language;` |
| `ReplaceLayout: Boolean` | `Boolean` | `__property bool ReplaceLayout;` |

## Events

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `OnBeforeAsk: TsgcPivotAIBeforeAskEvent` | [TsgcPivotAIBeforeAskEvent](../types/TsgcPivotAIBeforeAskEvent.md) | `__property TsgcPivotAIBeforeAskEvent OnBeforeAsk;` |
| `OnLayout: TsgcPivotAILayoutEvent` | [TsgcPivotAILayoutEvent](../types/TsgcPivotAILayoutEvent.md) | `__property TsgcPivotAILayoutEvent OnLayout;` |
| `OnApplied: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnApplied;` |
| `OnError: TsgcPivotAIErrorEvent` | [TsgcPivotAIErrorEvent](../types/TsgcPivotAIErrorEvent.md) | `__property TsgcPivotAIErrorEvent OnError;` |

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

