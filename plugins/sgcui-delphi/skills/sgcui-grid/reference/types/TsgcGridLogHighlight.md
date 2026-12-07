# TsgcGridLogHighlight

kind: class
unit: sgcGrid_LogLink

## Properties

| Delphi | Type |
| --- | --- |
| `Text: string` | `string` |
| `RegEx: Boolean` | `Boolean` |
| `CaseSensitive: Boolean` | `Boolean` |
| `Field: TsgcGridLogField` | [TsgcGridLogField](./TsgcGridLogField.md) |
| `BackColor: TsgcUIColor` | `TsgcUIColor` |
| `ForeColor: TsgcUIColor` | `TsgcUIColor` |
| `Bold: Boolean` | `Boolean` |
| `Enabled: Boolean` | `Boolean` |

## Methods

```pascal
procedure Assign(Source: TPersistent);
function Valid: Boolean;
function Matches(const aEntry: TsgcGridLogEntry): Boolean;
```

