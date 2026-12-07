# TsgcHTMLAIColumns

kind: class
unit: sgcHTML_AI

## Properties

| Delphi | Type |
| --- | --- |
| `Count: Integer (read-only)` | `Integer` |
| `Items[aIndex: Integer]: TsgcHTMLAIColumn (read-only)` | [TsgcHTMLAIColumn](./TsgcHTMLAIColumn.md) |

## Methods

```pascal
procedure Clear;
function Add(const aName: string; aDataType: TsgcHTMLAIDataType = aidtString; const aCaption: string = '') : TsgcHTMLAIColumn;
function IndexOf(const aName: string): Integer;
function Find(const aName: string): TsgcHTMLAIColumn;
function Fingerprint: string;
```

