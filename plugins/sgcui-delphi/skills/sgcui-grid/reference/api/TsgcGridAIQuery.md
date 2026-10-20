# TsgcGridAIQuery

unit: sgcGridWS_AI

Add `sgcGridWS_AI` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `GridData: TsgcGridData` | [TsgcGridData](../types/TsgcGridData.md) | `__property TsgcGridData * GridData;` |
| `Active: Boolean` | `Boolean` | `__property bool Active;` |
| `Assistant: TsgcHTMLAIAssistant` | `TsgcHTMLAIAssistant` | `__property TsgcHTMLAIAssistant * Assistant;` |
| `Grid: TComponent` | `TComponent` | `__property TComponent * Grid;` |

## Events

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `OnApplied: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnApplied;` |
| `OnError: TsgcGridAIErrorEvent` | [TsgcGridAIErrorEvent](../types/TsgcGridAIErrorEvent.md) | `__property TsgcGridAIErrorEvent OnError;` |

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

