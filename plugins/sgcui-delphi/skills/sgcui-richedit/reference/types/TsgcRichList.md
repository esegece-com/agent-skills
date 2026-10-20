# TsgcRichList

kind: class
unit: sgcRichEdit_Styles

## Properties

| Delphi | Type |
| --- | --- |
| `Id: Integer (read-only)` | `Integer` |
| `Levels[aIndex: Integer]: TsgcRichListLevel` | [TsgcRichListLevel](./TsgcRichListLevel.md) |

## Methods

```pascal
procedure Assign(Source: TPersistent);
procedure InitBullets;
procedure InitNumbers;
function MarkerText(aLevel: Integer; const aCounters: array of Integer) : TsgcRichString;
```

