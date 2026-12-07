# TsgcPivotFormatRules

kind: class
unit: sgcPivotGrid_Format

## Properties

| Delphi | Type |
| --- | --- |
| `Items[Index: Integer]: TsgcPivotFormatRule` | [TsgcPivotFormatRule](./TsgcPivotFormatRule.md) |

## Events

| Delphi | Type |
| --- | --- |
| `OnChange: TNotifyEvent` | `TNotifyEvent` |

## Methods

```pascal
function Add: TsgcPivotFormatRule;
function Evaluate(aMeasure: Integer; aValue: Double; aKind: TsgcPivotItemKind; aMin, aMax: Double; var aBack, aFore: TsgcUIColor; var aBold: Boolean): Boolean;
function Evaluate(aMeasure: Integer; aValue: Double; aKind: TsgcPivotItemKind; aMin, aMax: Double; var aBack, aFore: TsgcUIColor; var aBold: Boolean; var aBar, aIcon: TsgcPivotFormatRule): Boolean;
function HasGraphics: Boolean;
```

