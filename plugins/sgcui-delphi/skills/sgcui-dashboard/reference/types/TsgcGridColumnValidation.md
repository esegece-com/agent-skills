# TsgcGridColumnValidation

kind: class
unit: sgcGrid_Columns

## Properties

| Delphi | Type |
| --- | --- |
| `Column: TsgcGridColumn (read-only)` | `TsgcGridColumn` |
| `Required: Boolean` | `Boolean` |
| `MinValue: string` | `string` |
| `MaxValue: string` | `string` |
| `EditMask: string` | `string` |
| `Pattern: string` | `string` |
| `ErrorText: string` | `string` |

## Methods

```pascal
procedure Assign(Source: TPersistent);
function Active: Boolean;
function Check(const aValue: Variant; const aText: string; const aFormatSettings: TFormatSettings; out aMessage: string): Boolean;
```

