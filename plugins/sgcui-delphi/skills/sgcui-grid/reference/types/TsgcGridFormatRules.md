# TsgcGridFormatRules

kind: class
unit: sgcGrid_Format

## Properties

| Delphi | Type |
| --- | --- |
| `Items[Index: Integer]: TsgcGridFormatRule` | [TsgcGridFormatRule](./TsgcGridFormatRule.md) |

## Events

| Delphi | Type |
| --- | --- |
| `OnChange: TNotifyEvent` | `TNotifyEvent` |

## Methods

```pascal
function Add: TsgcGridFormatRule;
function Prepare(aColumns: TsgcGridColumns): Boolean;
procedure EvaluateRow(aData: TsgcGridData; aRow: Integer);
function ApplyToCell(aCol: Integer; var aBack, aFore: TsgcUIColor; var aBold: Boolean): Boolean;
function AddIconSet(const aFieldName: string; aSet: TsgcGridIconSet; const aHigh, aLow: string): TsgcGridFormatRule;
```

