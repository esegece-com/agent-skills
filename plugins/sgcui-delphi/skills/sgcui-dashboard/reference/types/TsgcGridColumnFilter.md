# TsgcGridColumnFilter

kind: class
unit: sgcGrid_Columns

## Properties

| Delphi | Type |
| --- | --- |
| `Column: TsgcGridColumn (read-only)` | `TsgcGridColumn` |
| `Values: TStrings (read-only)` | `TStrings` |
| `ValuesMode: TsgcGridFilterValuesMode (read-only)` | `TsgcGridFilterValuesMode` |
| `Blanks: Boolean (read-only)` | `Boolean` |
| `Operator1: TsgcGridFilterOperator` | `TsgcGridFilterOperator` |
| `Value1: string` | `string` |
| `Join: TsgcGridFilterJoin` | `TsgcGridFilterJoin` |
| `Operator2: TsgcGridFilterOperator` | `TsgcGridFilterOperator` |
| `Value2: string` | `string` |

## Methods

```pascal
procedure Assign(Source: TPersistent);
procedure BeginUpdate;
procedure EndUpdate;
procedure Clear;
function Active: Boolean;
procedure SetValues(aMode: TsgcGridFilterValuesMode; aValues: TStrings; aBlanks: Boolean);
procedure SetCondition(aOperator: TsgcGridFilterOperator; const aValue: string);
```

