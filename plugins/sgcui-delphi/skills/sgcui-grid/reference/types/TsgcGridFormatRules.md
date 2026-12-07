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
function Add(const aFieldName: string; aOperator: TsgcGridFormatOperator; const aValue: string; aBackColor: TsgcUIColor; aForeColor: TsgcUIColor = 0; aBold: Boolean = False): TsgcGridFormatRule;
function Prepare(aColumns: TsgcGridColumns): Boolean;
procedure EvaluateRow(aData: TsgcGridData; aRow: Integer);
function ApplyToCell(aCol: Integer; var aBack, aFore: TsgcUIColor; var aBold: Boolean): Boolean;
function ApplyToCell(aCol: Integer; var aStyle: TsgcGridRuleStyle): Boolean;
function AddIconSet(const aFieldName: string; aSet: TsgcGridIconSet; const aHigh, aLow: string): TsgcGridFormatRule;
function AddDataBar(const aFieldName: string; aBarColor: TsgcUIColor = 0): TsgcGridFormatRule;
function AddColorScale(const aFieldName: string; aMinColor, aMaxColor: TsgcUIColor; aMidColor: TsgcUIColor = 0): TsgcGridFormatRule;
```

