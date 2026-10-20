# TsgcGridFormatRule

kind: class
unit: sgcGrid_Format

## Properties

| Delphi | Type |
| --- | --- |
| `FieldName: string` | `string` |
| `Value: string` | `string` |
| `Value2: string` | `string` |
| `BackColor: TsgcUIColor` | `TsgcUIColor` |
| `ForeColor: TsgcUIColor` | `TsgcUIColor` |
| `Bold: Boolean` | `Boolean` |
| `Italic: Boolean` | `Boolean` |
| `Underline: Boolean` | `Boolean` |
| `StrikeOut: Boolean` | `Boolean` |
| `ApplyToRow: Boolean` | `Boolean` |
| `Enabled: Boolean` | `Boolean` |
| `StopOnMatch: Boolean` | `Boolean` |
| `Icon: TsgcGridFormatIcon` | [TsgcGridFormatIcon](./TsgcGridFormatIcon.md) |
| `IconColor: TsgcUIColor` | `TsgcUIColor` |
| `ImageIndex: Integer` | `Integer` |
| `IconOnly: Boolean` | `Boolean` |

## Methods

```pascal
procedure Assign(Source: TPersistent);
function Matches(const aValue: Variant; aDataType: TsgcGridDataType): Boolean;
```

