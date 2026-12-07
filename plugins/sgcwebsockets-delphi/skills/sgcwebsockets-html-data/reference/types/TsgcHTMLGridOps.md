# TsgcHTMLGridOps

kind: class
unit: sgcHTML_AI

## Properties

| Delphi | Type |
| --- | --- |
| `Filters: TsgcHTMLAIFilters (read-only)` | [TsgcHTMLAIFilters](./TsgcHTMLAIFilters.md) |
| `Sorts: TsgcHTMLAISorts (read-only)` | [TsgcHTMLAISorts](./TsgcHTMLAISorts.md) |
| `Highlights: TsgcHTMLAIHighlights (read-only)` | [TsgcHTMLAIHighlights](./TsgcHTMLAIHighlights.md) |
| `GroupBy: string` | `string` |
| `Limit: Integer` | `Integer` |
| `Explanation: string` | `string` |

## Methods

```pascal
procedure Clear;
function IsEmpty: Boolean;
procedure Assign(aSource: TsgcHTMLGridOps);
function ToJSON: string;
function FromJSON(const aJSON: string; aColumns: TsgcHTMLAIColumns = nil; aMaxLimit: Integer = 0): Boolean;
function ToText: string;
```

