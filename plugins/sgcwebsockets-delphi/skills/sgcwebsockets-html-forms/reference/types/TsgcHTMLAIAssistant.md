# TsgcHTMLAIAssistant

kind: class
unit: sgcHTML_AI

## Properties

| Delphi | Type |
| --- | --- |
| `Chat: TsgcAI_Chat` | [TsgcAI_Chat](./TsgcAI_Chat.md) |
| `Provider: TsgcHTMLAIProvider` | [TsgcHTMLAIProvider](./TsgcHTMLAIProvider.md) |
| `APIKey: string` | `string` |
| `Model: string` | `string` |
| `BaseUrl: string` | `string` |
| `AllowRowDataToProvider: Boolean` | `Boolean` |
| `Language: string` | `string` |
| `CacheMinutes: Integer` | `Integer` |
| `MaxRows: Integer` | `Integer` |
| `MaxLimit: Integer` | `Integer` |
| `UseRuleBasedFallback: Boolean` | `Boolean` |
| `Version: String (read-only)` | `String` |

## Events

| Delphi | Type |
| --- | --- |
| `OnBeforeQuery: TsgcHTMLAIBeforeQueryEvent` | [TsgcHTMLAIBeforeQueryEvent](./TsgcHTMLAIBeforeQueryEvent.md) |
| `OnAIError: TsgcHTMLAIErrorEvent` | [TsgcHTMLAIErrorEvent](./TsgcHTMLAIErrorEvent.md) |

## Methods

```pascal
function HasProvider: Boolean;
function ResolveLanguage: string;
procedure ClearCache;
function QueryToGridOps(const aQuery: string; aColumns: TsgcHTMLAIColumns; aOps: TsgcHTMLGridOps): Boolean;
function QueryToPivotOps(const aQuery: string; aColumns: TsgcHTMLAIColumns; aOps: TsgcHTMLPivotOps): Boolean;
function SuggestColumnValues(const aPrompt: string; aRows: TStrings; aValues: TStrings): Boolean;
function SmartPaste(const aText: string; aFields: TsgcHTMLAIColumns; aValues: TStrings): Boolean;
function Summarize(aRows: TStrings; out aText: string): Boolean;
function ValidateGridOpsJSON(const aJSON: string; aColumns: TsgcHTMLAIColumns; aOps: TsgcHTMLGridOps): Boolean;
function ValidatePivotOpsJSON(const aJSON: string; aColumns: TsgcHTMLAIColumns; aOps: TsgcHTMLPivotOps): Boolean;
function RuleBasedGridOps(const aQuery: string; aColumns: TsgcHTMLAIColumns; aOps: TsgcHTMLGridOps): Boolean;
function RuleBasedPivotOps(const aQuery: string; aColumns: TsgcHTMLAIColumns; aOps: TsgcHTMLPivotOps): Boolean;
function RuleBasedSmartPaste(const aText: string; aFields: TsgcHTMLAIColumns; aValues: TStrings): Boolean;
```

