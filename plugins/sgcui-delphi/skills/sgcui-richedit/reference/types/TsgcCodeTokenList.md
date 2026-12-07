# TsgcCodeTokenList

kind: class
unit: sgcRichEdit_Code_Highlighter

## Properties

| Delphi | Type |
| --- | --- |
| `Items[aIndex: Integer]: TsgcCodeToken (read-only)` | [TsgcCodeToken](./TsgcCodeToken.md) |

## Methods

```pascal
procedure Clear;
procedure Add(aStart, aLength: Integer; aKind: TsgcCodeTokenKind);
function Count: Integer;
function KindAt(aCol: Integer): TsgcCodeTokenKind;
function IndexAt(aCol: Integer): Integer;
```

