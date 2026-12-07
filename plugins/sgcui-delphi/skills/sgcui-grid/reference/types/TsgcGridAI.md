# TsgcGridAI

kind: class
unit: sgcGrid_AI

## Properties

| Delphi | Type |
| --- | --- |
| `GridData: TsgcGridData` | [TsgcGridData](./TsgcGridData.md) |
| `Busy: Boolean (read-only)` | `Boolean` |
| `LastOps: TsgcGridAIOps (read-only)` | [TsgcGridAIOps](./TsgcGridAIOps.md) |
| `LastExplanation: string (read-only)` | `string` |
| `LastError: string (read-only)` | `string` |
| `Active: Boolean` | `Boolean` |
| `Provider: TsgcUIAIProvider` | [TsgcUIAIProvider](./TsgcUIAIProvider.md) |
| `Grid: TComponent` | `TComponent` |
| `UseRuleBasedFallback: Boolean` | `Boolean` |
| `SendSampleValues: Boolean` | `Boolean` |
| `MaxSampleValues: Integer` | `Integer` |
| `Language: string` | `string` |

## Events

| Delphi | Type |
| --- | --- |
| `OnBeforeAsk: TsgcUIAIBeforeAskEvent` | [TsgcUIAIBeforeAskEvent](./TsgcUIAIBeforeAskEvent.md) |
| `OnApplied: TNotifyEvent` | `TNotifyEvent` |
| `OnError: TsgcUIAIErrorEvent` | [TsgcUIAIErrorEvent](./TsgcUIAIErrorEvent.md) |

## Methods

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

