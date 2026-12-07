# TsgcHTMLAIProposals

kind: class
unit: sgcHTML_Component_Grid

## Properties

| Delphi | Type |
| --- | --- |
| `Column: string` | `string` |
| `Count: Integer (read-only)` | `Integer` |
| `Items[aIndex: Integer]: TsgcHTMLAIProposal (read-only)` | [TsgcHTMLAIProposal](./TsgcHTMLAIProposal.md) |

## Methods

```pascal
procedure Clear;
function Add(aRowIndex: Integer; const aValue: string): TsgcHTMLAIProposal;
function IndexOfRow(aRowIndex: Integer): Integer;
function ValueOfRow(aRowIndex: Integer): string;
function Remove(aRowIndex: Integer): Boolean;
```

